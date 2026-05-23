# Gossipper XML Reference

Operational reference for authoring Gossipper XML scenarios. Pinned to
**Gossipper 0.1.60-rtcpmuxpatch2**. Read this when you need a command's full attribute
list, the full action catalog, a keyword you can't find in the skeleton,
or any partial-support flag.

For specialized patterns (auth, 3PCC, media) → `patterns.md`.

## Top-level commands — full attribute reference

### `<send>`

Emit a SIP message. Body inside `<![CDATA[ ... ]]>`.

| Attribute | Meaning |
|---|---|
| `retrans="<ms>"` | UDP retransmit interval. **Silently ignored on TCP/TLS.** |
| `start_rtd="name"` | Begin a named round-trip-duration timer. |
| `counter="name"` | Bump a named counter on each send; appears in summary JSON. |
| `display="text"` | Short label shown in trace screens. |
| `next="label_id"` | Unconditional jump after this step. |
| `test="$varname"` | Execute only if variable is set. |
| `chance="0.0–1.0"` | Probability of taking the `next` branch. |
| `condexec="$var"` | Execute step only if variable set. |
| `condexec_inverse="$var"` | Execute step only if variable unset. |

### `<recv>`

Expect a SIP message. One of `request=` or `response=` is required.

| Attribute | Meaning |
|---|---|
| `request="METHOD"` | Match a request method (`INVITE`, `BYE`, …). |
| `response="N"` | Match a response status code (`200`, `401`, …). |
| `optional="true"` | Skip silently if not received (e.g., `100 Trying`). |
| `timeout="<ms>"` | Override default wait. |
| `rtd="name"` | Close a named RTD timer started by a previous `start_rtd`. |
| `start_rtd="name"` | Begin a new RTD timer. |
| `rrs="true"` | Capture Record-Route stack into `[routes]` and `[next_url]`. |
| `auth="true"` | Extract WWW-Authenticate / Proxy-Authenticate challenge for later `[authentication]` expansion. See `patterns.md` (auth). |
| `counter="name"` | Bump a named counter on match. |
| `next` / `test` / `chance` / `condexec` / `condexec_inverse` | As on `<send>`. |

### `<pause>`

| Attribute | Meaning |
|---|---|
| `milliseconds="N"` | Wait time. |
| `distribution="fixed\|uniform\|normal"` | Distribution shape; defaults to fixed. |

### `<nop>`

No-op container for `<action>` blocks and branching. Accepts the common
branching attributes (`next`, `test`, `condexec`, …).

### `<label>`

Jump target. `id="name"`. No other attributes.

### `<timewait>`

Post-call linger before the next call starts. `milliseconds="N"`.

### `<sendCmd>` / `<recvCmd>`

3PCC peer coordination. See `patterns.md` (3PCC) for full usage.
`<sendCmd dest="peer_name">` with CDATA body. First `<recvCmd>` in a
slave scenario adopts the Call-ID from the inbound peer message.

### `<init>`

Pre-call setup block. Wraps `<nop>`, `<pause>`, `<label>`, `<action>`,
and (in 3PCC) `<sendCmd>` / `<recvCmd>`.

## Common attributes (cross-command)

These behave identically on `send` / `recv` / `nop` / `pause` / `sendCmd` / `recvCmd`:

| Attribute | Meaning |
|---|---|
| `next="label_id"` | Jump unconditionally after this step. |
| `test="$varname"` | Gate execution on a variable being set (non-empty). |
| `chance="0.5"` | Probability of taking the `next` branch. |
| `condexec="$var"` | Execute step only if `$var` is set. |
| `condexec_inverse="$var"` | Execute step only if `$var` is unset. |
| `counter="name"` | Increment named counter; aggregated in summary JSON. |
| `display="text"` | Short label for trace screen output. |
| `start_rtd="name"` (send) / `rtd="name"` (recv) | Round-trip-duration timer; reported in summary JSON under `rtd.<name>`. |

**Gotcha:** `chance` + `condexec` don't mix cleanly with `optional`
recv. If you need probabilistic branching combined with an optional
provisional response, structure with `<label>` + `<jump>` instead.

## `_unexp.main` fallback

When gossipper receives a SIP message that doesn't match the currently
expected `<recv>`, it looks for a `<label id="_unexp.main"/>`. If
present, control jumps there with `$_unexp.retaddr` set to the original
recv index — useful for handling stray responses (in-dialog NOTIFYs,
late retransmits, peer-initiated CANCEL).

If `_unexp.main` is not defined, the call fails with classification
`unexpected_sip`. Partial support: catches stray SIP-level messages,
not transport-level surprises (TCP resets, TLS handshake failures).

## Actions

Actions go inside `<action>` blocks nested under `<send>`, `<recv>`, or
`<nop>`. Multiple actions in one block execute sequentially.

### Variables and math

| Action | Status | Notes |
|---|---|---|
| `<assign assign_to="var" value="N"/>` | supported | Numeric. |
| `<assignstr assign_to="var" value="text"/>` | supported | String. |
| `<todouble assign_to="var" variable="$src"/>` | supported | Cast to float. |
| `<add` / `<subtract` / `<multiply` / `<divide>` | supported | **Divide-by-zero fails call with `scenario_error`.** Guard with `<test>` first. |
| `<strcmp variable="$a" variable2="$b" assign_to="result"/>` | supported | String compare. |
| `<test variable="$a" compare="equal\|not_equal\|greater_than\|less_than\|greater_than_equal\|less_than_equal" value="N" assign_to="result"/>` | supported | Conditional test. |
| `<sample value="min=N max=N [step=N] [seed=N]" assign_to="var"/>` | partial | Deterministic integer sampler. |

### Extraction / parsing

| Action | Status | Notes |
|---|---|---|
| `<ereg regexp="..." search_in="hdr\|msg\|body" header="Hdr:" assign_to="var" check_it="true"/>` | supported | Regex extract from last_message. `assign_to` may be a comma list to capture multiple groups; use `[$1]`, `[$2]`, … in templates. |
| `<urlencode variable="$src" assign_to="dst"/>` | supported | |
| `<urldecode variable="$src" assign_to="dst"/>` | supported | |
| `<gettimeofday assign_to="sec,usec"/>` | supported | Wall clock; two vars expected. |

### Flow control / logging

| Action | Status | Notes |
|---|---|---|
| `<jump value="label_id"/>` | supported | Unconditional jump. |
| `<log message="text"/>` | supported | INFO-level log; appears in `-trace_logs` and as `action.log` OTLP event. |
| `<warning message="text"/>` | supported | WARN-level log. |

### Auth (server-side)

| Action | Status | Notes |
|---|---|---|
| `<verifyauth assign_to="ok" username="alice" password="s3cret"/>` | supported | Validates Authorization header. MD5 + SHA-256, qop=auth. See `patterns.md` (auth). |

### CSV injection

| Action | Status | Notes |
|---|---|---|
| `<lookup file="path" key="$k" assign_to="var"/>` | partial | First-column CSV lookup using `-infindex`. |
| `<insert file="path" value="row"/>` | partial | Append a CSV row. |
| `<replace file="path" line="$n" value="row"/>` | partial | Replace a CSV row. |

For templated reads inside SIP bodies, use the `[fieldN file=path]`
keyword instead — see "Keywords / CSV injection" below.

### Destination switching

| Action | Status | Notes |
|---|---|---|
| `<setdest host="..." port="N" protocol="udp"/>` | partial | **Only `u1` / `ui` / server-UDP transport modes.** TCP/TLS not supported — split the scenario instead. |

### External execution

| Action | Status | Notes |
|---|---|---|
| `<exec command="..."/>` | partial | Run OS shell command. **Output is NOT captured into variables — side effects only.** |
| `<exec int_cmd="..."/>` | partial | Internal built-in command. |
| `<exec rtp_stream="..."/>` | supported | Media stream control. See `patterns.md` (media). |
| `<exec play_pcap_audio="path"/>` | supported | Replay audio PCAP with original inter-packet timing; G.711 decoded. |
| `<exec play_pcap_video="path"/>` / `<exec play_pcap_image="path"/>` | partial | Raw RTP forward; no decode. |
| `<exec send_dtmf="0-9*#A-D"/>` | supported | RFC 2833 telephone-event. See `patterns.md` (media). |
| `<exec rtp_record="start,<wav>[,duplex]"/>` / `<exec rtp_record="stop"/>` | supported | 16-bit PCM mono 8 kHz; G.711 decoded. See `patterns.md` (media). |
| `<exec rtpcheck="min_packets=N timeout_ms=N direction=any\|send\|recv\|both"/>` | partial | Pragmatic activity counting — NOT SIPp-grade jitter/loss validation. For quality verdicts, use the analyze skill on RTCP data. |

## Variables

### Scopes

| Declaration | Scope |
|---|---|
| `<Global variables="a,b"/>` | Shared across all calls in the run. |
| `<User variables="x,y"/>` | Per logical user — multiplied by `-users`. |
| `<Reference variables="z"/>` | Parsed and held; reserved for future validation. **Not actively enforced.** Use sparingly. |

### Syntax

- In SIP message bodies (templating): `[$varname]`.
- In actions (operand): `$varname`.
- Positional from `<ereg>` capture groups: `[$1]`, `[$2]`, … (1-indexed).

## Keywords (templating language)

All keywords expand at message-send time. Square-bracket syntax.

### Network / identity

| Keyword | Source |
|---|---|
| `[service]` | Value of `-s` (default `service`). |
| `[remote_host]`, `[remote_ip]`, `[remote_port][+N]` | `-rsa` target. |
| `[local_ip]`, `[local_ip_type]` (`4`\|`6`), `[local_port][+N]` | `-i` / `-p`. |
| `[transport]` | `UDP` / `TCP` / `TLS`. `ui` mode renders as UDP. |
| `[server_ip]` | UAS bind. |
| `[pid]` | Gossipper process PID. |

### Call identity

| Keyword | Meaning |
|---|---|
| `[call_id]` | Gossipper-generated Call-ID. Supports `prefix///[call_id]` syntax. 3PCC adopts the inbound `recvCmd` Call-ID. |
| `[cseq]` | Auto-incrementing CSeq for this dialog. Non-ACK requests advance the counter; ACK steps echo the CSeq of the preceding INVITE / re-INVITE per RFC 3261 §17.1.1.3. Don't hardcode CSeq values. |
| `[last_cseq_number]` | CSeq of last received message. |
| `[branch]` | Auto-generated Via branch (`z9hG4bK…`). |
| `[call_number]` | Sequential call number for this engine (1-indexed). |
| `[msg_index]` | Current step index in scenario. |

### Message echo / extraction

| Keyword | Meaning |
|---|---|
| `[last_message]` | Full text of most recent received SIP message. |
| `[last_Header:]` | Value of `Header:` from last received message (e.g. `[last_From:]`). |
| `[last_Request_URI]` | Request-URI of last received request. |
| `[next_url]` | Pre-computed next-hop URI when `rrs="true"` was used. |
| `[routes]` | Record-Route stack captured via `rrs="true"`. |
| `[peer_tag_param]` | Tag from peer side. |

### Media

| Keyword | Meaning |
|---|---|
| `[media_ip]`, `[media_ip_type]` | RTP local bind. |
| `[media_port][+N]` | RTP local port. |
| `[rtpstream_audio_port][+N]` | Audio stream port. |
| `[rtpstream_video_port][+N]` | Video stream port (= `media_port + 2`). |
| `[auto_media_port][+N]` | Auto-picked free port. |

### Trunk identity

| Keyword | Source |
|---|---|
| `[trunk_from]` | `-sip_from`. |
| `[trunk_pai]` | `-sip_pai`. |
| `[trunk_provider]` | `-sip_provider`. |
| `[trunk_extra]` | `-sip_extra_header`. |

### Auth

| Keyword | Meaning |
|---|---|
| `[authentication]` | Generates digest auth header in response to 401/407. Uses `-au` / `-ap` by default. MD5 and SHA-256, qop=auth. Inline override: `[authentication username=alice password=secret]`. See `patterns.md` (auth). |

### CSV injection

| Keyword | Meaning |
|---|---|
| `[fieldN file=path]` | Nth column of current row in injection file. Default row strategy sequential; can be `random` or pinned via `line=N` / `line=$var`. |
| `[file path]` | Entire file inline. |

### Users / multi-user

| Keyword | Meaning |
|---|---|
| `[users]` | Value of `-users`. |
| `[userid]` | Current logical user index. |
| `[dynamic_id][+N]` | Multi-IP user ID for `ui` / `cln` modes. |

### Length / framing

| Keyword | Meaning |
|---|---|
| `[len]` | Content-Length of body that follows. Use as `Content-Length: [len]`. |
| `[fill variable=N text="X"]` | Pad body to length N with character X. |

### Time

| Keyword | Meaning |
|---|---|
| `[date]` | RFC 2822 UTC with literal `GMT`. |
| `[timestamp]` | Unix epoch ms. |
| `[clock_tick][+N]` | Monotonic tick. |

### DTMF

| Keyword | Meaning |
|---|---|
| `[dtmf_digits]` | Buffered received DTMF for this call. |

### Variable expansion

| Keyword | Meaning |
|---|---|
| `[$varname]` | Current value of a Global / User / local variable. |
| `[$N]` | Positional from `<ereg>` capture groups (1-indexed). |

### Gossipper-specific oddities

- **`[sipp_version]` renders `Gossipper`** — NOT `SIPp`. If a peer
  parses `User-Agent: SIPp/...`, hardcode it; don't use this keyword.
- **`[tdmmap]` is a STUB** — always renders `0.0.0/0`. The `-tdmmap`
  CLI flag is not parsed. Don't use it for anything load-bearing.

## Transport modes (`-t`) — authoring implications

The transport is chosen at runtime by gossipper-run, but the scenario
must be authored compatibly. Reference:

| `-t` | Role | Authoring constraint |
|---|---|---|
| `u1` (default) | UDP shared socket | Most permissive. `setdest` works. |
| `un` | UDP per-call | `setdest` works. Cap with `-max_socket`. |
| `ui` | UDP multi-IP | Needs `-inf`. Use `[dynamic_id]`. `ip_field` placement matters. |
| `s1` / `sn` | UAS UDP aliases | Map to `u1` / `un` — **NOT TLS** despite the "s". |
| `t1` / `tn` | TCP shared / per-call | UDP `retrans` ignored. Reconnect only on `t1`. |
| `l1` / `ln` | TLS shared / per-call | Needs TLS flags at runtime (`-tls_cert`, `-tls_key`). |
| `cl` / `cln` | Client TLS aliases | → `l1` / `ln`. |
| `sl` | Server TLS alias | → `l1`. Needs cert/key. |

**Dynamic destination switching mid-call over TCP/TLS isn't supported.**
Author around it by splitting into multiple scenarios.

## Comprehensive gotchas

The SKILL.md "Always-remember" list plus everything else:

1. **CDATA wraps every SIP body.** Bare `<`, `>`, `&` in SDP otherwise
   break XML parsing.
2. **`Content-Length: [len]` on every message with a body.** Peers
   parse oddly without it; no loud failure.
3. **`retrans` is UDP-only.** Silently ignored on TCP/TLS.
4. **Line endings: `\n` in CDATA.** Gossipper inserts `\r\n` on the wire.
5. **`[tdmmap]` stub.** Renders `0.0.0/0`. Don't use.
6. **`setdest` only on `u1` / `ui` / server-UDP.**
7. **`-t s1` / `sn` are UDP aliases, not TLS** — TLS is `l1` / `sl`.
8. **`[sipp_version]` renders `Gossipper`** — hardcode if peer
   fingerprints `SIPp`.
9. **`<exec command="...">` doesn't capture output** — side effects only.
   For output capture, write to a file and parse via `<lookup>` or
   `[file path]`.
10. **Integer divide-by-zero fails the call** with `scenario_error`.
    Guard with `<test>`.
11. **`chance` and `condexec` don't mix with `optional` recv** — use
    `<label>` + `<jump>` for combined logic.
12. **Built-in `-sn` scenarios cannot be PUT** via `/api/v1/scenario`
    — they have no file path. To override, write custom XML and load
    via file or `POST /api/v1/scenario/apply` with XML body.
13. **`<Reference variables>` is parsed but not enforced** — reserved
    for future validation. Don't rely on it.
14. **First `<recvCmd>` in a 3PCC slave adopts the Call-ID** from the
    inbound peer message. The slave scenario can then use `[call_id]`
    matching the master's. See `patterns.md` (3PCC).
