# Gossipper Authoring Patterns

Specialized patterns beyond basic UAC/UAS authoring. Each section
includes the runtime flags the scenario depends on — record these
for the handoff to gossipper-run.

For core syntax → `xml-reference.md`.

## Auth

### UAC handling 401/407 digest challenge

Pattern for REGISTER or INVITE that gets challenged and re-sent with
credentials.

```xml
<send retrans="500"><![CDATA[
  REGISTER sip:[remote_ip] SIP/2.0
  Via: SIP/2.0/[transport] [local_ip]:[local_port];branch=[branch]
  Max-Forwards: 70
  From: <sip:[service]@[remote_ip]>;tag=[call_number]
  To: <sip:[service]@[remote_ip]>
  Call-ID: [call_id]
  CSeq: [cseq] REGISTER
  Contact: <sip:[service]@[local_ip]:[local_port]>
  Expires: 3600
  Content-Length: 0

]]></send>

<recv response="100" optional="true"/>
<recv response="401" auth="true"/>

<send><![CDATA[
  REGISTER sip:[remote_ip] SIP/2.0
  Via: SIP/2.0/[transport] [local_ip]:[local_port];branch=[branch]
  Max-Forwards: 70
  From: <sip:[service]@[remote_ip]>;tag=[call_number]
  To: <sip:[service]@[remote_ip]>
  Call-ID: [call_id]
  CSeq: [cseq] REGISTER
  Contact: <sip:[service]@[local_ip]:[local_port]>
  [authentication]
  Expires: 3600
  Content-Length: 0

]]></send>

<recv response="200"/>
```

How it works:

- `auth="true"` on the `<recv response="401">` extracts the
  `WWW-Authenticate` (or `Proxy-Authenticate` for 407) header into
  per-call state.
- `[authentication]` in the next send expands to a complete
  `Authorization:` (or `Proxy-Authorization:`) header using the stored
  challenge.
- Algorithm: MD5 and SHA-256 with `qop=auth`. Other modes (qop=auth-int,
  AKAv1) not supported.

**Inline credential override** (when `-au` / `-ap` aren't right):

```
[authentication username=alice password=secret]
```

**Required runtime flags:**

- `-au <username>` and `-ap <password>` — unless using inline override.

**Gotchas:**

- 407 (proxy auth) works the same way — `auth="true"` handles both 401
  and 407 challenges identically; `[authentication]` picks the right
  response header automatically.
- CSeq increments automatically between the two sends (different
  transactions). Don't manually hardcode CSeq values.
- The challenged request must be re-sent **inside the same dialog**
  (same Call-ID, same From-tag) — using `[call_id]` and the
  `[call_number]` tag handles this.

### UAS validating digest

Pattern for a UAS that requires authenticated requests.

```xml
<recv request="REGISTER">
  <action>
    <verifyauth assign_to="auth_ok" username="alice" password="s3cret"/>
  </action>
</recv>

<send condexec="$auth_ok"><![CDATA[
  SIP/2.0 200 OK
  [last_Via:]
  [last_From:]
  [last_To:];tag=[call_number]
  [last_Call-ID:]
  [last_CSeq:]
  Content-Length: 0

]]></send>

<send condexec_inverse="$auth_ok"><![CDATA[
  SIP/2.0 401 Unauthorized
  [last_Via:]
  [last_From:]
  [last_To:];tag=[call_number]
  [last_Call-ID:]
  [last_CSeq:]
  WWW-Authenticate: Digest realm="example.com", nonce="abc123", algorithm=MD5, qop="auth"
  Content-Length: 0

]]></send>
```

`<verifyauth>` checks the inbound `Authorization` header against the
given credentials. Sets `auth_ok` to non-empty on success, empty on
failure. MD5 + SHA-256, `qop=auth`.

**Required runtime flags:** none — credentials are inline in the
scenario.

**Gotchas:**

- The first incoming REGISTER has no `Authorization` header — verifyauth
  fails, the 401 is sent, the client re-tries with credentials, and the
  second pass succeeds. The scenario above handles both passes; loop
  over multiple recvs if needed.
- Realm in `WWW-Authenticate` must match what the client expects.

### TLS mutual auth

Not scenario-controlled. The scenario uses `[transport]` (which renders
`TLS` when the run is in `-t l1` / `ln` / `sl`); cert/key/CA paths are
runtime concerns.

**Required runtime flags:**

- `-tls_cert <path>` — server or client certificate.
- `-tls_key <path>` — corresponding private key.
- `-tls_ca <path>` — CA bundle for peer verification.
- `-tls_skip_verify=false` — enforce peer verification (default).

The scenario itself is identical to the UDP/TCP version aside from
using `[transport]`. No XML differences for mutual vs one-way TLS.

## 3PCC (Third Party Call Control)

Coordinates two or more gossipper instances. Master instance drives
the flow; slave instances respond to peer messages.

Peer transport: TCP between gossipper instances on a coordination port,
independent of the SIP transport.

### Master entry pattern

```xml
<scenario name="3pcc-master">
  <Global variables="party_a_tag"/>

  <send retrans="500"><![CDATA[
    INVITE sip:partyA@[remote_ip]:[remote_port] SIP/2.0
    Via: SIP/2.0/[transport] [local_ip]:[local_port];branch=[branch]
    Max-Forwards: 70
    From: <sip:master@[local_ip]>;tag=[call_number]
    To: <sip:partyA@[remote_ip]>
    Call-ID: [call_id]
    CSeq: [cseq] INVITE
    Contact: <sip:master@[local_ip]:[local_port]>
    Content-Length: 0

  ]]></send>

  <recv response="100" optional="true"/>
  <recv response="200" rtd="invite_a"/>

  <send><![CDATA[
    ACK sip:partyA@[remote_ip]:[remote_port] SIP/2.0
    Via: SIP/2.0/[transport] [local_ip]:[local_port];branch=[branch]
    Max-Forwards: 70
    From: <sip:master@[local_ip]>;tag=[call_number]
    To: <sip:partyA@[remote_ip]>;tag=[peer_tag_param]
    Call-ID: [call_id]
    CSeq: [cseq] ACK
    Content-Length: 0

  ]]></send>

  <!-- Notify the slave: party A is up; you may now INVITE party B. -->
  <sendCmd dest="slave">
    <![CDATA[
      Call-ID: [call_id]
      From: <sip:master@[local_ip]>;tag=[call_number]
    ]]>
  </sendCmd>

  <!-- Wait for slave to confirm party B is connected. -->
  <recvCmd/>

  <!-- ... continue with bridge logic, then BYE both parties ... -->

  <timewait milliseconds="4000"/>
</scenario>
```

### Slave entry pattern

**Critical:** the first step MUST be `<recvCmd/>`. That message's
Call-ID is adopted into `[call_id]` for the rest of the slave scenario
— letting both sides share a logical call identity.

```xml
<scenario name="3pcc-slave">
  <!-- First step: adopt Call-ID from master's sendCmd. -->
  <recvCmd/>

  <send retrans="500"><![CDATA[
    INVITE sip:partyB@[remote_ip]:[remote_port] SIP/2.0
    Via: SIP/2.0/[transport] [local_ip]:[local_port];branch=[branch]
    Max-Forwards: 70
    From: <sip:slave@[local_ip]>;tag=[call_number]
    To: <sip:partyB@[remote_ip]>
    Call-ID: [call_id]
    CSeq: [cseq] INVITE
    Contact: <sip:slave@[local_ip]:[local_port]>
    Content-Length: 0

  ]]></send>

  <recv response="100" optional="true"/>
  <recv response="200" rtd="invite_b"/>

  <send><![CDATA[
    ACK sip:partyB@[remote_ip]:[remote_port] SIP/2.0
    Via: SIP/2.0/[transport] [local_ip]:[local_port];branch=[branch]
    Max-Forwards: 70
    From: <sip:slave@[local_ip]>;tag=[call_number]
    To: <sip:partyB@[remote_ip]>;tag=[peer_tag_param]
    Call-ID: [call_id]
    CSeq: [cseq] ACK
    Content-Length: 0

  ]]></send>

  <!-- Notify master: party B connected. -->
  <sendCmd dest="master">
    <![CDATA[
      Call-ID: [call_id]
    ]]>
  </sendCmd>

  <!-- ... wait for BYE from party B or signal from master ... -->

  <timewait milliseconds="4000"/>
</scenario>
```

### Init-block coordination

`<init>` may contain `<sendCmd>` / `<recvCmd>` for setup-state sharing
before any SIP message goes out. Useful when slaves need data from the
master before they can start.

```xml
<init>
  <!-- Master tells slave its bind address before starting. -->
  <sendCmd dest="slave">
    <![CDATA[
      master_ip: [local_ip]
      master_port: [local_port]
    ]]>
  </sendCmd>
</init>
```

### Call-ID adoption rules

- A `<recvCmd/>` step adopts the inbound message's `Call-ID:` header
  into `[call_id]` — but only if `[call_id]` hasn't been used yet in
  this scenario.
- This is why `<recvCmd/>` is typically the **first** step in a slave
  scenario.
- If you need multiple distinct Call-IDs in one scenario (rare),
  capture inbound Call-IDs via `<ereg>` into named variables.

### Peer file — NOT THIS SKILL'S JOB

The peer coordination CSV (`name;host:port` rows passed as
`-cmd_peers peers.txt -cmd_name master`) is a **deployment artifact**
owned by gossipper-run.

**Required runtime flags (to be communicated to gossipper-run):**

- `-cmd_peers <path>` — peer file.
- `-cmd_name <name>` — this instance's name; must match a row in the
  peer file.
- `-cmd_listen_port <port>` — local coordination port.
- Peer instances must be started in coordinated order (slaves before
  master, typically). Document this in the scenario's top comment.

## Media / RTP

Endpoints are auto-discovered from the last received SDP (`m=audio`,
`m=video`, `m=image` lines). Local bind comes from `[local_ip]` +
`[media_port]`.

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
<!-- File-based audio. path, loop_count (-1 = infinite), payload_type, codec -->
<exec rtp_stream="audio.raw,1,0,PCMU/8000"/>

<!-- Synthetic tone -->
<exec rtp_stream="synthetic"/>

<!-- Live microphone (default ALSA device) -->
<exec rtp_stream="mic"/>
<exec rtp_stream="mic,hw:0,0"/>     <!-- specific ALSA device -->

<!-- Echo received audio back -->
<exec rtp_stream="echo"/>

<!-- Replay PCAP preserving inter-packet timing -->
<exec play_pcap_audio="recording.pcap"/>

<!-- Stream control -->
<exec rtp_stream="pause"/>
<exec rtp_stream="resume"/>
<exec rtp_stream="stop"/>
```

**Audio file formats:** `.raw` (raw PCM bytes matching the codec) or
`.wav` (mono 8 kHz, 8 or 16-bit PCM).

**Loop counts:** `-1` = infinite, `0` = no loop, `N` = N repetitions.

### DTMF

```xml
<exec send_dtmf="1234#"/>
```

RFC 2833 telephone-event. Payload type derived from the negotiated SDP.
Standard inter-digit timing — not configurable in the scenario.

To receive and inspect inbound DTMF, use `[dtmf_digits]` keyword.

### Recording

```xml
<send>
  <action>
    <exec rtp_record="start,/var/log/gossipper/call.wav"/>
  </action>
</send>

<!-- ... call body ... -->

<send>
  <action>
    <exec rtp_record="stop"/>
  </action>
</send>
```

Output: 16-bit PCM mono 8 kHz `.wav`. Add `,duplex` for stereo
(L = sent, R = received).

**Gotcha:** non-G.711 codecs (OPUS, G.722) advance time as silence in
the recorded WAV — recordings are NOT lossless for those codecs. For
lossless capture, use a side `tcpdump` and analyze separately.

**Alternative:** for run-wide recording without scenario edits, use
`-record_wav_dir <dir>` at runtime instead.

### Activity check

```xml
<exec rtpcheck="min_packets=50 timeout_ms=3000 direction=both"/>
```

Direction values: `any`, `send`, `recv`, `both` (alias `bidirectional`).

**Partial support:** packet counting only. Not SIPp-grade jitter / loss
/ out-of-order validation. For media quality verdicts, use the analyze
skill on RTCP data — not this.

### SRTP

Runtime-controlled, NOT scenario-controlled:

- `-media_srtp` — enable SRTP. Negotiates SDES (`a=crypto inline:`) or
  DTLS-SRTP (`a=fingerprint` + `a=setup:`).
- `-media_reject_srtp` — explicitly reject SRTP offers.

**The scenario's SDP body must include the appropriate `a=crypto` /
`a=fingerprint` lines** — gossipper does not auto-inject them. Author
them into the SDP block manually if SRTP is needed.

### ICE / TURN

Pragmatic support for BUNDLE and trickle ICE in JSON form. UDP TURN
relay via `-turn_server` + credentials.

**Not supported:** browser-grade ICE nomination, TCP TURN. For
end-to-end ICE testing, gossipper isn't the right tool — point users
to a real WebRTC test harness.

### SDP authoring notes

When authoring SDP inside a SIP body:

- Keep media line ports consistent with `[media_port]` and
  `[rtpstream_video_port]`.
- Codec `a=rtpmap:` lines must match payload types in the codec table
  above for streams gossipper itself plays.
- `c=` line uses `[media_ip]`, not `[local_ip]` (they may differ if the
  run sets `-mi`).

Example minimal SDP:

```
v=0
o=- [timestamp] [timestamp] IN IP4 [media_ip]
s=gossipper
c=IN IP4 [media_ip]
t=0 0
m=audio [media_port] RTP/AVP 0
a=rtpmap:0 PCMU/8000
```

**Required runtime flags for media scenarios:**

- `-mi <ip>` — media bind IP, if different from `-i`.
- `-mp <port>` — media base port; defaults vary by mode.
- `-media_srtp` / `-media_reject_srtp` — SRTP policy.
- `-record_wav_dir <dir>` — for run-wide recording (alternative to
  per-scenario `<exec rtp_record>`).

## Injection CSV authoring

When a scenario references an injection file — via the `[fieldN file=path]`
keyword, or the `<lookup>` / `<insert>` / `<replace>` actions, or the
runtime `-inf <path>` flag — this skill authors the file alongside the
scenario XML.

### Format

- Plain CSV, one row per call.
- Separator: `;` (semicolon), per SIPp inheritance.
- Encoding: UTF-8, no BOM.
- Trailing newline at end of file.
- Lines beginning with `#` are comments and ignored at parse.
- No header row — `#` comment line documents columns instead.
- **Row strategy:** sequential by default; selectable via `random` or pinned via `line=N` / `line=$var` per the `[fieldN file=path]` keyword. (Verified against `docs/02-build-skill-reference.md` "CSV injection" section, 2026-05-25.)

### Column convention

Columns are referenced by index in the scenario via `[fieldN file=path]`
(zero-based). Document column meaning in a `#` comment at the top of
the file so the file is self-explanatory to humans and downstream
agents.

```
# Columns: 0=username, 1=domain, 2=password, 3=destination
alice;voicenter.test;s3cret;5551001
bob;voicenter.test;hunter2;5551002
carol;voicenter.test;P@ssw0rd;5551003
```

### Row rotation strategies

Set in the scenario at the keyword call site:

| Strategy | Syntax |
|---|---|
| Sequential (default) | `[field0 file=users.csv]` — advances one row per call |
| Random | `[field0 file=users.csv strategy=random]` |
| Pinned by line number | `[field0 file=users.csv line=3]` (1-indexed, skipping `#` comments) |
| Pinned by variable | `[field0 file=users.csv line=$row]` |

When the run exhausts rows under sequential strategy, behavior wraps
to row 1.

### Keyed lookup (separate from rotation)

`<lookup file="users.csv" key="$username" assign_to="match"/>` does a
first-column key match against the file. Use this when calls need
**keyed retrieval** (e.g. look up the password matching a specific
username) rather than **per-call rotation**.

The `-infindex <field>` runtime flag can change which column is used
as the lookup key.

### Handoff to gossipper-run

Hand the CSV path along with the scenario in the build → run handoff
under "Companion injection CSV path(s)". Run wires it via `-inf <path>`.
