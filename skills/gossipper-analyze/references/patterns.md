# Analysis Patterns

How-to-act on Gossipper outputs. Pinned to Gossipper 0.1.60-rtcpmuxpatch2.

Read `output-schema-reference.md` for field-level lookups. This document covers analytical patterns layered on top of the schemas.

## Per-class failure triage

The summary JSON does not carry a `failures.*` per-class breakdown — the binary does not pre-classify failures. To determine which class dominates, parse the `error` field of each per-call record against the regex table in `SKILL.md` → "Failure classification". The `timeouts` scalar in summary JSON counts timeout-class failures directly. For all other classes, tally from the call records. Per-class triage paths:

### `timeout` dominates

Most common failure mode. Either the peer isn't responding, or the scenario's `-recv_timeout_ms` is too tight for the path.

1. Check time-series in `*_stats.log` — `delta_failure_timeout` over time. Steady? → systemic. Spike at a moment? → transient (peer overload, network blip).
2. In `*_err.log`, look for `"timeout"` lines with `command.index` and `expected` — tells you which scenario step is timing out.
3. If `command.index` is consistent → that specific step has a real timeout problem (likely peer-side latency). If varied → general path issue.
4. Cross-check `invite_rtt.max` from summary JSON — if max (in nanoseconds; divide by 1 000 000 for ms) is just under `-recv_timeout_ms`, the threshold is borderline.

**Possible recommendations:** raise `-recv_timeout_ms` (run skill) if the path is genuinely slow; reduce `-r` rate (run skill) if timeouts correlate with rate spikes; escalate for HOMER/qryn correlation if production traffic to the same target shows the same latency profile.

### `unexpected_sip` dominates

Peer is responding, but not with what the scenario expects.

1. Open `*_error_codes.log` — unexpected response codes are tabulated with their expected counterparts. Fastest triage step.
2. Common patterns:
   - 401 / 407 unexpected → auth flow issue. Hand back to build skill if the scenario doesn't handle the challenge.
   - 487 (Request Terminated) → usually benign if the scenario sends CANCEL deliberately.
   - 503 / 480 → peer overload or maintenance. Real production signal.
3. Sample a few unexpected exchanges from `*_msg.log` to confirm what's on the wire.
4. Remember `_unexp.main` recovery — if the scenario has a fallback label and it succeeds, the call still classifies as `success`. Don't double-count.

**Possible recommendations:** scenario adjustment (build skill) if the flow is wrong; rate or transport change (run skill) if peer overload is suspected; escalate for HOMER/qryn lookup if production has the same code pattern.

### `transport_error` dominates

Socket-level — connection refused, reset, TLS handshake failure.

1. Read `*_err.log` first. Transport errors are always logged here with the underlying cause.
2. Common patterns:
   - "connection refused" → target down or wrong port.
   - "i/o timeout" on TCP → peer not accepting.
   - "tls: handshake failure", "x509: certificate" → TLS misconfiguration (cert chain, SNI, verify).
3. Confirm transport: `-t l1` / `cl` for TLS; `-t s1` / `sn` are UDP aliases despite the "s" prefix. If the user expected TLS and the run used `-t s1`, that's the bug.
4. For TLS: `-tls_skip_verify` defaults to `true` (lab); strict prod needs `-tls_ca <ca.pem>` + `-tls_skip_verify=false`.

**Possible recommendations:** flag/transport fix (run skill); TLS material verification; production-side reachability check via HOMER/qryn.

### `parse_error` dominates

Peer sent something gossipper's SIP parser couldn't tolerate. Rare. Real signal when it happens.

1. `*_err.log` + `*_msg.log` together — find the malformed message.
2. Common causes: missing `Content-Length` with a body present, malformed Via, exotic SDP, non-RFC headers from a quirky peer.
3. Usually a peer-side bug, not a gossipper bug.

**Possible recommendations:** capture the message, surface to the peer vendor; no skill-side fix typically.

### `scenario_error` dominates

Scenario XML failed at runtime — division by zero, missing variable, action returned bad data.

1. `*_err.log` — the runtime error is logged with action context.
2. Hand back to build skill with the error message and the scenario file. This is a scenario bug, not a runtime config issue.

### `cancelled` — timing-dependent

End-of-soak SIGINT or `-timeout_global` produces benign `cancelled`. Mid-run `cancelled` is a real failure (operator stopped a run, or API stop fired).

1. Compare `cancelled` count to the timestamps of the last active calls (from `*_stats.log` or `*_short.log`).
2. If all `cancelled` cluster at the end → orderly shutdown. Subtract from "real" failures.
3. If scattered through the run → real disruptions. Investigate.

**Recommendation:** for orderly shutdowns, exclude `cancelled` from the verdict; flag the volume as a note, not a failure.

## Codec → ms conversion

Per-call record jitter fields (`media.RTCPMaxJitter`, `media.RTCPMinJitter`, `media.RTCPJitterSum`, `media.RTPRecvInterarrivalJitterPeak`) are RTP timestamp units. Summary JSON may also emit conditional RTCP jitter fields (e.g. `rtcp_max_jitter_ts`) when RTCP RR blocks are received; these follow the same unit convention.

| Codec(s) | Clock | Divide by | Example: 240 TS → ms |
|---|---|---|---|
| PCMU / PCMA / G722 / iLBC | 8 kHz | 8 | 30 ms |
| OPUS | 48 kHz | 48 | 5 ms |
| H264 | 90 kHz | 90 | 2.67 ms |

**Reporting convention:**

```
RTCPMaxJitter_ms: 30 (converted from 240 RTP TS units, codec: PCMU @ 8 kHz)
```

Always declare the codec assumption. If the codec isn't inferable from the scenario SDP or per-call record, flag as a data-quality note and ask the user before reporting a ms value.

### When the codec isn't obvious

- Built-in `-sn uac/uas` scenarios don't carry SDP — no codec to infer. Ask.
- Custom XML with `[codec]` keyword — read the scenario.
- Per-call record `media.*` — check `head -1 calls.jsonl | jq '.media'` first.
- Mixed-codec runs — pick the dominant codec from per-call records; flag the assumption.

## Health threshold authoring by run intent

When the user wants threshold values, propose by intent. User confirms; gossipper-run wires `-health_*` on the next invocation. This skill never sets flags itself.

### SOC monitor — synthetic sanity for production-shape

Tight thresholds. Any failure indicates something worth looking at.

```
-health_min_success_ratio              0.99
-health_max_timeouts                   0
-health_max_failed_calls               <int(total_calls * 0.01)>
-health_max_rtcp_fraction_lost         0.02
-health_max_rtcp_jitter_ts             <codec-specific; e.g. 240 for PCMU @ 30 ms>
-health_min_rtp_packets_recv_per_call  <floor; e.g. 100 for a 2s call at 50 pkts/s>
```

### Soak — capacity test, hours-long

Looser. Expect some `cancelled` at shutdown. Treat sustained failure rate, not absolute count.

```
-health_min_success_ratio        0.95
-health_max_rtcp_fraction_lost   0.05
-health_max_rtcp_jitter_ts       <codec-specific; ~1.5x SOC value>
```

Don't set `-health_max_failed_calls` for soaks — failure count scales with duration. Use ratio instead.

### Regression check — post-deploy gate

Strictest. After a change, anything failing is suspect.

```
-health_min_success_ratio        1.0
-health_max_failed_calls         0
-health_max_timeouts             0
-health_max_rtcp_fraction_lost   <same as SOC>
```

`max_failed_calls: 0` means any failure fails the gate — by design.

### Smoke test — basic liveness

Minimal. Just enough to know the path works at all.

```
-health_min_success_ratio        0.95
```

That's it. Other dimensions don't matter for a smoke.

### Threshold conversion notes

- `-health_max_rtcp_jitter_ts` takes **RTP timestamp units**. Compute: `desired_ms × sample_rate_kHz`. For PCMU @ 30 ms: `30 × 8 = 240`. Declare the conversion in the proposal so the user can sanity-check.
- `-health_min_rtp_packets_recv_per_call` depends on call duration and packetization. For 20 ms ptime @ 2 s call: 100 packets nominal; set floor at 90 (10% tolerance).

## Correlation strategy

The skill surfaces handles into HOMER/qryn; it doesn't query. The downstream query layer takes over from there.

### Picking Call-IDs to surface

Don't dump every failed Call-ID — that's noise. Curate:

- **One Call-ID per failure class** that's present. Best representative: median-duration failed call of each class.
- **Cap at ~20 total.** Beyond that, the consumer needs a different query (aggregate-level), not individual IDs.
- For runs with hundreds of failures of one class, also note total count and time-range — the consumer can query class-wide.

### Time window inference

The downstream query layer needs a time window to filter. Always surface:

- `started_at` — from summary JSON.
- `finished_at` — from summary JSON.
- Buffer: subtract 30 s from start, add 30 s to end — production HEP capture sometimes runs a few seconds behind. Note the buffer in the findings.

For per-failure-spike windows (when `delta_failure_*` shows a burst), narrow to the burst time-range using `*_stats.log` timestamps.

### Correlation keys cheat-sheet

| Key | Where it comes from | Used by |
|---|---|---|
| `hep_capture_id` | Run report → set by run via `-hep_capture_id` | HEP filter in HOMER/qryn |
| `self_tag` | Run report → set by run via `-log_attr self_tag=...` | OTEL resource-attr filter in qryn |
| Call-ID | Per-call record `call_id`, OTLP `call.*` events, `*_short.log` | Join key across summary/calls/HEP/OTEL |
| Time window | Summary JSON `started_at` / `finished_at` | All store filters |
| Target IP/port | Run report → from `-rsa` in invocation | HEP-by-endpoint filter |

## Findings report — filling each section

The Findings report block (in SKILL.md) is the handoff. Notes on filling each section:

### `Run identifier`

Format as `<self_tag>` if set, else `cap=<hep_capture_id>` if set, else "(no correlation IDs set on run)". Don't leave blank — the consumer needs *something* to reference.

### `Verdict`

- `pass` — exit 0, no health breach, no data-quality concerns severe enough to invalidate the result.
- `breach` — exit 2, OR exit 0 with post-hoc threshold breach when `-health_*` wasn't set.
- `hard_error` — exit 1, run didn't finalize. Summary JSON may be missing.

`pass` with data-quality notes is still `pass` — flag the notes separately.

### `Failure breakdown`

Always list all six classes, even zero counts. Consistency makes the block scannable.

### `Latency`

Report avg + max for `invite_rtt` and `call_length` (both paths are top-level in summary JSON; values are nanoseconds — divide by 1 000 000 for ms). For percentiles, compute from `*_rtt.log` if present — avg + max alone don't show distribution.

Custom RTDs: include them when they exist. If a scenario declares e.g. `auth_rtd` and `media_setup_rtd`, both belong in the report.

### `Media`

Omit the entire block if `media.*` is absent (non-RTP scenario). When present, always include the codec assumption on the same line as the converted ms value.

### `Health`

If `-health_*` was set, mirror `health.passed` + `findings[]` from summary JSON. If not, run post-hoc thresholds (or skip the block and note "thresholds not configured").

### `Correlation pointers`

Fill from the Run report's correlation IDs + curated Call-IDs (see above). If `hep_addr` was omitted, skip the HEP-related lines and note "HEP mirror not configured."

### `Threshold proposals`

Include only if asked, or if the analysis surfaced a candidate threshold the user should consider. Don't propose thresholds reflexively — they're a tool, not a default deliverable.

### `Data-quality notes`

Every concern that affects verdict confidence goes here. See the dedicated section below.

### `Recommended next step`

Pick exactly one. See "Rerun-vs-escalate decision" below.

## `jq` / `awk` recipes

Common extractions used across the workflow.

### Call records — basic queries

```bash
# Field discovery (always do this on first encounter)
head -1 calls.jsonl | jq 'keys_unsorted'

# Failed Call-IDs only (success:false = any failure class)
jq -r 'select(.success == false) | .call_id' calls.jsonl

# Failed Call-IDs with error message
jq -r 'select(.success == false) | "\(.call_id)\t\(.error)"' calls.jsonl

# One representative per error pattern (median duration, grouped by first 40 chars of error)
jq -s '
  map(select(.success == false))
  | group_by(.error[0:40])
  | map(sort_by(.duration_ms) | .[length/2 | floor])
  | map({error, call_id, duration_ms})
' calls.jsonl

# Calls slower than threshold
jq -r 'select(.duration_ms > 5000) | "\(.call_id)\t\(.duration_ms)"' calls.jsonl
```

### Summary JSON — quick reads

```bash
# Verdict triangle: success_ratio + timeouts + health (failures.* not emitted by binary)
jq '{success_ratio, timeouts, failed_calls, health}' summary.json

# Latency summary (values are nanoseconds; divide by 1_000_000 for ms)
jq '{
  invite_rtt_avg_ms: (.invite_rtt.average / 1000000),
  invite_rtt_max_ms: (.invite_rtt.max / 1000000),
  call_length_avg_ms: (.call_length.average / 1000000),
  call_length_max_ms: (.call_length.max / 1000000)
}' summary.json

# Media counters from summary
jq '.media' summary.json
```

### Trace stats — time-series

```bash
# Per-interval timeout deltas — find the burst moment
awk -F, 'NR==1{for(i=1;i<=NF;i++) col[$i]=i; next}
  {print $col["timestamp"], $col["delta_failure_timeout"]}' run_stats.log

# When did success ratio first drop below 0.95?
awk -F, 'NR==1{for(i=1;i<=NF;i++) col[$i]=i; next}
  $col["success_ratio"]+0 < 0.95 {print; exit}' run_stats.log
```

### RTT percentiles

```bash
# p50, p95, p99 of invite_rtt from *_rtt.log
awk -F, '$3=="invite"{print $4}' run_rtt.log | sort -n | awk '
  BEGIN{c=0} {a[c++]=$1} END{
    print "p50:", a[int(c*0.50)]
    print "p95:", a[int(c*0.95)]
    print "p99:", a[int(c*0.99)]
  }'
```

## Data-quality flag handling

Surface honestly, don't bury. Data-quality notes are a separate dimension from the verdict — a `pass` verdict with three data-quality notes is still a pass, but the consumer knows confidence is lower.

### `dropped_logs > 0`

OTLP buffer overflowed. `dropped_logs` is exposed via the `engine.stopped` OTLP event (not in summary JSON). Any analysis that pulled per-event OTLP data is incomplete. Summary JSON is still authoritative for aggregate verdicts.

**Surface as:** `OTLP stream incomplete (dropped_logs=<n> from engine.stopped event). Summary JSON authoritative for aggregates; per-event analysis is partial.`

### Summary JSON missing

Process didn't reach end-of-run. Either SIGKILL'd, crashed, or still running.

**Surface as:** `Verdict: hard_error. Summary JSON not produced — based on *_err.log only. Recommend rerun.` Don't fabricate verdict numbers.

### Codec ambiguous

No SDP in scenario, no codec in per-call record. ms values would be guesses.

**Surface as:** `Codec not inferable. RTCP jitter reported in RTP TS units only. Ask user for codec to convert to ms.`

### Per-call record fields missing

The inventory recipe (`head -1 ... | jq 'keys_unsorted'`) returned fewer fields than expected.

**Surface as:** `Per-call records missing expected fields: <list>. Some analyses (<which>) skipped. Verify gossipper version — schema may have evolved.`

### `cancelled` interpretation

If `cancelled` count is non-trivial, always state interpretation:

**Surface as:** `cancelled: <n> (all at shutdown; benign)` OR `cancelled: <n> (scattered; investigate)`.

## Rerun-vs-escalate decision

When a run shows failure, the recommendation is one of:

1. **Rerun with parameter change** (gossipper-run).
2. **Rerun with scenario change** (gossipper-build first, then gossipper-run).
3. **Escalate** for production correlation against HOMER/qryn.

Decision logic:

| Failure signal | Action |
|---|---|
| All failures concentrated in one time window | Rerun with same params — transient noise, see if it reproduces |
| Failure rate steady through the run | Rerun with parameter change (lower rate, looser timeout, different transport) |
| `parse_error` from peer | Capture sample message; surface to peer vendor; no skill-side fix |
| `scenario_error` | Hand back to build skill; rerun after fix |
| Failure pattern matches a known production incident time | Escalate for HOMER/qryn correlation |
| Same target IP, same failure profile as production HEP shows for real users | Escalate; synthetic is reproducing a real issue |
| Synthetic passes but production HEP shows the same target struggling | Escalate; synthetic doesn't reach the relevant load |

When in doubt, lead with the most actionable recommendation. The user (or autonomous controller) decides whether to act.
