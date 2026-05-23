# gossipper-build — Scenario Authoring Reference

Read `01-gossipper-foundations.md` first. This document covers everything
needed to author valid Gossipper XML scenarios, audited against
`docs/compatibility.md` on Gossipper 0.1.60-rtcpmuxpatch2.

## Build-vs-pick decision

Before authoring a custom scenario, check whether a built-in covers it.
Built-in scenarios are referenced via `-sn <name>` and require no XML file:

| Built-in (`-sn`) | Role | What it does |
|---|---|---|
| `uac` (default) | client | Plain INVITE → 200 → ACK → BYE |
| `uas` | server | UAS answering INVITE → 180 → 200, BYE handler |
| `management` | server | UAS with HTTP API + dynamic scenario hot-reload |
| `invite_media` | client | INVITE with RTP media attached |
| `invite_media_early` | client | Early media (183 Session Progress with SDP) |
| `invite_media_early_180` | client | Early media variant signaled with 180 |

Author a custom XML scenario when behavior diverges from these. Built-ins
cannot be PUT via `/api/v1/scenario` (no file path) — they're hard-coded.
Override by writing a custom XML and loading via file or
`POST /api/v1/scenario/apply` with XML body.

## File skeleton

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<scenario name="descriptive-name">
  <Global variables="g1,g2"/>
  <User variables="u1,u2"/>

  <init>
    <nop>
      <action>
        <assign assign_to="counter" value="0"/>
      </action>
    </nop>
  </init>

  <send retrans="500"><![CDATA[
    INVITE sip:[service]@[remote_ip]:[remote_port] SIP/2.0
    ...
  ]]></send>

  <recv response="100" optional="true"/>
  <recv response="180" optional="true"/>
  <recv response="200" rtd="invite"/>

  <send><![CDATA[
    ACK sip:[service]@[remote_ip]:[remote_port] SIP/2.0
    ...
  ]]></send>

  <pause milliseconds="1000"/>

  <send><![CDATA[
    BYE sip:[service]@[remote_ip]:[remote_port] SIP/2.0
    ...
  ]]></send>

  <recv response="200"/>
  <timewait milliseconds="4000"/>
</scenario>
```

SIP message bodies go inside `<![CDATA[ ... ]]>`. Author with `\n`; gossipper
normalizes to `\r\n` on the wire.

## Commands (top-level scenario steps)

| Command | Purpose | Key attributes |
|---|---|---|
| `<send>` | Emit a SIP message | `retrans="<ms>"` (UDP only), `next`, `test`, `chance`, `condexec` |
| `<recv>` | Expect a SIP message | `request="METHOD"` OR `response="N"`; `optional="true"`, `timeout="<ms>"`, `rtd="name"`, `start_rtd="name"`, `rrs="true"`, `auth="true"`, `next` |
| `<pause>` | Wait | `milliseconds="N"`, `distribution="fixed\|uniform\|normal"` |
| `<nop>` | No-op container for actions/branching | `next`, `test`, `condexec` |
| `<label>` | Jump target | `id="name"` |
| `<timewait>` | Post-call linger | `milliseconds="N"` |
| `<sendCmd>` | 3PCC outbound peer message | `dest="peer_name"`, optional `From` |
| `<recvCmd>` | 3PCC inbound peer message | First incoming `recvCmd` adopts the Call-ID into `[call_id]` |
| `<init>` | Pre-call setup block | Contains nop/pause/label/actions + sendCmd/recvCmd |

### Common attributes on `send`/`recv`/`nop`/`pause`/`sendCmd`/`recvCmd`

- `next="label_id"` — jump unconditionally after this step.
- `test="$varname"` — gate execution on a variable being set.
- `chance="0.5"` — 50% probability of taking the `next` branch.
- `condexec="$var"` / `condexec_inverse="$var"` — execute step only if variable set / unset.
- `counter="name"` — bump named counter; appears in summary JSON.
- `display="text"` — short label shown in trace screens.
- `start_rtd="name"` (on send) / `rtd="name"` (on recv) — measure round-trip duration; reported as named timer in summary JSON.

### `_unexp.main` fallback

If gossipper receives a SIP message that doesn't match the current expected
recv, it looks for a label named `_unexp.main`. If found, control jumps
there with `$_unexp.retaddr` set to the original recv index. If not found,
the call fails with classification `unexpected_sip`. Partial — catches
stray SIP but not transport-level surprises.

## Actions

Actions go inside `<action>` blocks nested under `send`, `recv`, or `nop`.
Multiple actions in one block execute sequentially.

| Action | Status | Notes |
|---|---|---|
| `ereg` | supported | Regex extract from last_message into variable; `regexp=`, `assign_to=`, `header=`, `search_in=`, `check_it=` |
| `assign` | supported | Numeric assignment; `assign_to=`, `value=` |
| `assignstr` | supported | String assignment |
| `todouble` | supported | Cast to float |
| `add`, `subtract`, `multiply`, `divide` | supported | Divide-by-zero fails call with `scenario_error` |
| `strcmp` | supported | String compare |
| `test` | supported | `compare="equal\|not_equal\|greater_than\|less_than\|greater_than_equal\|less_than_equal"` |
| `log` | supported | XML log line; appears in `-trace_logs` and as `action.log` OTLP event |
| `warning` | supported | Like log but level=warn |
| `jump` | supported | Unconditional jump to label |
| `gettimeofday` | supported | Wall clock to vars |
| `urlencode`, `urldecode` | supported | |
| `verifyauth` | supported | Server-side digest validation (MD5 + SHA-256, qop=auth) |
| `lookup` | partial | First-column CSV with `-infindex` |
| `setdest` | partial | Only `u1` / `ui` / server-UDP |
| `sample value="min=N max=N [step=N] [seed=N]"` | partial | Deterministic int sample |
| `insert`, `replace` | partial | Per-cell CSV mutation |
| `exec command="..."` | partial | OS exec; output NOT captured |
| `exec int_cmd="..."` | partial | Internal built-in |
| `exec rtp_stream="..."` | supported | See media section |
| `exec play_pcap_audio="path"` | supported | Decoded with original timing |
| `exec play_pcap_video=` / `play_pcap_image=` | partial | Raw RTP forward; no decode |
| `exec send_dtmf="0-9*#A-D"` | supported | RFC 2833 telephone-event |
| `exec rtp_record="start,<wav>[,duplex]"` / `"stop"` | supported | 16-bit PCM mono 8 kHz; G.711 decoded |
| `exec rtpcheck="..."` | partial | Activity counting only |

## Variables

Three scopes:

- `<Global variables="a,b"/>` — shared across all calls in the run.
- `<User variables="x,y"/>` — per logical user (multiplied by `-users`).
- `<Reference variables="z"/>` — parsed and held; reserved for future
  validation. Not actively enforced — use sparingly.

In scenarios: `[$varname]` (templating). In actions: `$varname`.

## Keywords (templating language)

All keywords expand at message-send time. Square-bracket syntax.

### Network / identity

- `[service]` — value of `-s` (default `service`).
- `[remote_host]`, `[remote_ip]`, `[remote_port][+N]` — `-rsa` target.
- `[local_ip]`, `[local_ip_type]` (`4`|`6`), `[local_port][+N]` — `-i`/`-p`.
- `[transport]` — `UDP`/`TCP`/`TLS`. `ui` mode renders as UDP.
- `[server_ip]` — UAS bind.
- `[pid]` — gossipper process PID.

### Call identity

- `[call_id]` — gossipper-generated. Supports `prefix///[call_id]` and
  3PCC adoption of inbound `recvCmd` Call-ID.
- `[cseq]` — auto-incrementing CSeq for this dialog.
- `[last_cseq_number]` — CSeq of last received message.
- `[branch]` — auto-generated Via branch (`z9hG4bK…`).
- `[call_number]` — sequential call number for this engine (1-indexed).
- `[msg_index]` — current step index in scenario.

### Message echo / extraction

- `[last_message]` — full text of most recent received SIP message.
- `[last_Header:]` — value of `Header:` from last received message
  (e.g. `[last_From:]`).
- `[last_Request_URI]` — Request-URI of last received request.
- `[next_url]` — pre-computed next-hop URI when `rrs="true"` was used.
- `[routes]` — Record-Route stack captured via `rrs="true"`.
- `[peer_tag_param]` — tag from peer side.

### Media

- `[media_ip]`, `[media_ip_type]` — RTP local bind.
- `[media_port][+N]` — RTP local port.
- `[rtpstream_audio_port][+N]` — audio stream port.
- `[rtpstream_video_port][+N]` — video stream port (= media_port + 2).
- `[auto_media_port][+N]` — auto-picked free port.

### Trunk identity

- `[trunk_from]`, `[trunk_pai]`, `[trunk_provider]`, `[trunk_extra]` — populated from `-sip_from`, `-sip_pai`, `-sip_provider`, `-sip_extra_header`.

### Auth

- `[authentication]` — generates digest auth header in response to 401/407.
  Uses `-au`/`-ap` by default. MD5 and SHA-256, `qop=auth`. Inline override:
  `[authentication username=alice password=secret]`.

### CSV injection

- `[fieldN file=path]` — Nth column of current row in injection file.
  Default row strategy sequential; can be `random` or pin via
  `line=N` / `line=$var`.
- `[file path]` — entire file inline.

### Users / multi-user

- `[users]` — value of `-users`.
- `[userid]` — current logical user index.
- `[dynamic_id][+N]` — multi-IP user ID for `ui`/`cln` modes.

### Length / framing

- `[len]` — Content-Length of body that follows. Standard usage:
  `Content-Length: [len]` in header section.
- `[fill variable=N text="X"]` — pad body to length N with character X.

### Time

- `[date]` — RFC 2822 UTC with literal `GMT`.
- `[timestamp]` — Unix epoch ms.
- `[clock_tick][+N]` — monotonic tick.

### Variable expansion

- `[$varname]` — current value of a Global/User/local variable.
- `[$N]` — positional from `ereg` capture groups (1-indexed).

### DTMF

- `[dtmf_digits]` — buffered received DTMF for this call.

### Gossipper-specific oddities

- `[sipp_version]` renders `Gossipper` — not `SIPp`. If a peer parses
  `User-Agent: SIPp/...`, hardcode it; don't use this keyword.
- **`[tdmmap]` is a STUB** — always renders `0.0.0/0`. The `-tdmmap` CLI
  is not parsed. Don't use it for anything load-bearing.

## Authentication patterns

### UAC handling 401/407

```xml
<recv response="401" auth="true"/>
<send>
  <![CDATA[
  REGISTER sip:[remote_ip] SIP/2.0
  Via: SIP/2.0/[transport] [local_ip]:[local_port];branch=[branch]
  From: <sip:[service]@[remote_ip]>;tag=[call_number]
  To: <sip:[service]@[remote_ip]>
  Call-ID: [call_id]
  CSeq: [cseq] REGISTER
  [authentication]
  Content-Length: 0

  ]]>
</send>
```

`auth="true"` on `<recv>` extracts the WWW-Authenticate / Proxy-Authenticate
challenge. Subsequent `[authentication]` expands using `-au`/`-ap`.

### UAS validating digest

```xml
<recv request="REGISTER">
  <action>
    <verifyauth assign_to="auth_ok" username="alice" password="s3cret"/>
  </action>
</recv>
```

Checks Authorization header against credentials. MD5 + SHA-256, qop=auth.

### TLS mutual auth

Not in scenario XML — set at runtime via `-tls_cert`/`-tls_key`/`-tls_ca`
and `-tls_skip_verify=false`. The scenario uses `[transport]` which renders
`TLS` when `-t l1`/`ln`/`sl` is active.

## Transport mode (`-t`) implications for authoring

| Mode | Role | Authoring constraint |
|---|---|---|
| `u1` (default) | UDP shared socket | Most permissive; `setdest` works |
| `un` | UDP per-call | `setdest` works; cap with `-max_socket` |
| `ui` | UDP multi-IP | Needs `-inf`; use `[dynamic_id]`; `ip_field` placement matters |
| `s1` / `sn` | UAS UDP aliases | Map to u1/un — **NOT TLS** despite the "s" |
| `t1` / `tn` | TCP shared / per-call | UDP `retrans` ignored; reconnect only on `t1` |
| `l1` / `ln` | TLS shared / per-call | Needs TLS flags at runtime |
| `cl` / `cln` | Client TLS aliases | → l1/ln |
| `sl` | Server TLS alias | → l1 (needs cert/key) |

`setdest` action only in `u1`/`ui`/server-UDP. Dynamic destination switching
mid-call over TCP/TLS isn't supported — author around it (separate scenarios).

## Media / RTP authoring

Endpoints auto-discovered from last SDP (`m=audio|video|image`). Local
bind from `[local_ip]` + `[media_port]`.

### Codec table

| Descriptor | Payload type | Clock | Packet duration |
|---|---|---|---|
| `PCMU/8000` | 0 | 8000 | 20 ms |
| `PCMA/8000` | 8 | 8000 | 20 ms |
| `G722/8000` | 9 | 8000 | 20 ms |
| `ILBC/8000` | 97 | 8000 | 30 ms |
| `H264/90000` | 96 | 90000 | 33 ms |
| `OPUS/48000` | 111 | 48000 | 20 ms |

### Stream sources

```xml
<!-- File-based audio stream -->
<exec rtp_stream="audio.raw,1,0,PCMU/8000"/>
<!-- path, loop_count (-1 = infinite), payload_type, codec -->

<!-- Synthetic tone -->
<exec rtp_stream="synthetic"/>

<!-- Live mic -->
<exec rtp_stream="mic"/>
<exec rtp_stream="mic,hw:0,0"/>  <!-- ALSA device -->

<!-- Echo received audio back -->
<exec rtp_stream="echo"/>

<!-- Replay PCAP preserving inter-packet timing -->
<exec play_pcap_audio="recording.pcap"/>

<!-- Stream control -->
<exec rtp_stream="pause"/>
<exec rtp_stream="resume"/>
<exec rtp_stream="stop"/>
```

Audio files: `.raw` (raw PCM bytes matching codec) or `.wav`
(mono 8 kHz, 8 or 16-bit PCM). Loop `-1` = infinite, `0` = no loop,
`N` = N repetitions.

### DTMF

```xml
<exec send_dtmf="1234#"/>
```

RFC 2833 telephone-event. Payload type from negotiated SDP. Standard
inter-digit timing.

### Recording

```xml
<send>
  <action>
    <exec rtp_record="start,/var/log/gossipper/call.wav"/>
  </action>
</send>
...
<send>
  <action>
    <exec rtp_record="stop"/>
  </action>
</send>
```

Add `,duplex` for stereo (L=sent, R=received). Output is 16-bit PCM mono
8 kHz (or stereo for duplex). Non-G.711 codecs advance time as silence —
recordings are not lossless for OPUS/G.722.

For run-wide recording without scenario edits, use `-record_wav_dir` at
runtime.

### Activity check

```xml
<exec rtpcheck="min_packets=50 timeout_ms=3000 direction=both"/>
```

Direction: `any`, `send`, `recv`, `both` (alias `bidirectional`). Pragmatic
packet counting — not SIPp-grade jitter/loss validation. For quality
verdicts, use the analyze skill on RTCP data instead.

### SRTP

Runtime-controlled, not scenario-controlled:

- `-media_srtp` — enable SRTP. Negotiates SDES (`a=crypto inline:`) or
  DTLS-SRTP (`a=fingerprint` + `a=setup:`).
- `-media_reject_srtp` — explicitly reject SRTP offers.

The scenario's SDP body must still include the appropriate `a=crypto` /
`a=fingerprint` lines — gossipper does not auto-inject them.

### ICE / TURN

Pragmatic support for BUNDLE and trickle ICE in JSON form. UDP TURN relay
via `-turn_server` + credentials. **No browser-grade ICE nomination, no
TCP TURN.** For end-to-end ICE testing, gossipper isn't the right tool.

## 3PCC scenario patterns

Coordinates multiple gossipper instances via TCP.

### Master scenario opens

```xml
<scenario name="3pcc-master">
  <send retrans="500"><![CDATA[
    INVITE sip:partyA@[remote_ip] SIP/2.0
    ...
  ]]></send>
  <recv response="200"/>

  <sendCmd dest="slave">
    <![CDATA[
      Call-ID: [call_id]
      From: <sip:master@[local_ip]>;tag=[call_number]
    ]]>
  </sendCmd>

  <recvCmd/>
  ...
</scenario>
```

### Slave scenario opens

```xml
<scenario name="3pcc-slave">
  <recvCmd/>  <!-- MUST be first step; adopts Call-ID from inbound -->

  <send><![CDATA[
    INVITE sip:partyB@[remote_ip] SIP/2.0
    Call-ID: [call_id]
    ...
  ]]></send>
  ...
  <sendCmd dest="master"><![CDATA[ Call-ID: [call_id] ]]></sendCmd>
</scenario>
```

### Init-block coordination

`<init>` may use `sendCmd`/`recvCmd` before any SIP message — useful for
setup-state sharing across peers.

### Peer file ownership

CSV `name;host:port` passed as `-cmd_peers peers.txt -cmd_name master`.
**Peer file authoring is NOT this skill's job** — it's a deployment artifact
owned by gossipper-run.

## Bundled reference corpus

Authoritative examples to crib from:

| File | Demonstrates |
|---|---|
| `testdata/scenarios/basic_uac.xml` | Vanilla custom UAC INVITE → 200 → BYE |
| `testdata/scenarios/auth_uac.xml` | Digest 401/407 challenge response |
| `testdata/scenarios/options_client.xml` | Out-of-call OPTIONS ping |
| `testdata/scenarios/options_server.xml` | Out-of-call OPTIONS responder |
| `testdata/scenarios/uac_pcap.xml` | UAC using `exec play_pcap_audio` |
| `testdata/scenarios/uas_pcap.xml` | UAS side of local two-sided PCAP demo |
| `testdata/scenarios/uac_dtmf_pcap.xml` | UAC sending DTMF over RTP |
| `testdata/scenarios/3pcc_master.xml` | 3PCC master entry pattern |
| `testdata/scenarios/3pcc_slave.xml` | 3PCC slave entry pattern (first step `recvCmd`) |

May be more files than these in the directory; enumerate via
`git ls-files testdata/scenarios/` on checkout. The above are the
README-referenced canonical examples.

## Authoring-specific gotchas

- **Built-in `-sn` scenarios are hard-coded.** Cannot be PUT via
  `/api/v1/scenario`. To override the built-in shape, write custom XML
  and load via file or `POST /api/v1/scenario/apply`.
- **`Content-Length: [len]`** must appear in every message that has a
  body. Forgetting it doesn't fail loudly — peers may accept and parse
  oddly.
- **`retrans` is UDP-only.** Setting on `<send>` in TCP/TLS is silently
  ignored.
- **CDATA matters.** Without `<![CDATA[ ... ]]>`, special characters in
  SIP bodies (especially `<`, `>`, `&` in SDP) break XML parsing.
- **Line endings inside CDATA** are normalized — author with `\n`,
  gossipper inserts `\r\n` on the wire.
- **`[sipp_version]`** renders `Gossipper`. If peer-side fingerprinting
  matters, hardcode the User-Agent.
- **`[tdmmap]`** stub renders `0.0.0/0`. Don't use it.
- **`setdest`** only on `u1`/`ui`/server-UDP.
- **`exec command="..."`** doesn't capture output into variables. Side
  effects only.
- **Integer divide by zero** fails the call with `scenario_error`. Guard
  with `test` first.
- **Branching via `chance`** and `condexec` doesn't mix cleanly with
  `optional` recv — if you need both, structure with `label`/`jump`.

## Authoring workflow recommendation

1. Decide UAC vs UAS (and 3PCC if multi-party).
2. Check if a built-in `-sn` covers it. If yes, no XML needed.
3. Start from the closest `testdata/scenarios/` example.
4. Declare any needed Global/User variables up front.
5. Write the SIP flow in CDATA blocks, using keywords liberally.
6. Add `rtd`/`start_rtd` timers on steps you care about measuring.
7. Add `counter` attributes on steps that need run-summary aggregation.
8. Validate by running against loopback UAS or built-in `-sn uas`
   (gossipper-run skill's job).
9. Iterate based on analyze-skill findings.
