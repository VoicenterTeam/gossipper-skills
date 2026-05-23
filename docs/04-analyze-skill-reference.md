# gossipper-analyze — Output Interpretation Reference

Read `01-gossipper-foundations.md` first. This document covers every output
channel Gossipper produces and how to interpret it, audited against
`docs/summary-json.md`, `docs/trace-schema-contract.md`, `docs/event-logging.md`,
and `internal/cli/config.go` on Gossipper 0.1.60-rtcpmuxpatch2.

## Output channel inventory

| Channel | When produced | Stability |
|---|---|---|
| Summary JSON | `-summary_json <path>` | **Stable** (`gossipper_summary_v1`) |
| Per-call records JSONL | `-call_records_jsonl <path>` | **Stable** (`gossipper_call_record_v1`) |
| Trace stats CSV | `-fd <sec>` (or `-trace_stat`) | **Stable header** |
| Trace RTT CSV | `-rtt_freq <calls>` (or `-trace_rtt`) | **Stable header** |
| Trace screen CSV | `-trace_screen` | **Stable header** |
| Trace counts CSV | `-trace_counts` | Not contracted |
| Trace short-msg CSV | `-trace_shortmsg` | Not contracted |
| Trace error-codes CSV | `-trace_error_codes` | Not contracted |
| SIP message log | `-message_file <path>` | Human-readable |
| Error log | `-error_file <path>` | Human-readable |
| `<log>` action log | `-log_file <path>` | Human-readable |
| OTLP events | `-log_otel_endpoint` / `-log_file_jsonl` / `-log_stdout` | Documented Kind enum; not formally versioned |
| HEP3 mirror to HOMER/qryn | `-hep_addr <host:port>` | SIP signaling + 5s RTCP aggregates |
| WAV per-call recordings | `-record_wav_dir <dir>` or `exec rtp_record` | 16-bit PCM 8 kHz |
| Summary HTML / PDF | `-summary_html`, `summary-to-pdf` subcmd | Derived from summary JSON |
| Stats API (live) | `GET /api/v1/stats`, `/api/v1/live` WS | Same shape as summary JSON snapshot |

Three of these are contractually stable: summary JSON, call records JSONL,
and the three named trace CSV headers. Treat them as the primary analyze
inputs; everything else is supplementary.

## Summary JSON (`gossipper_summary_v1`)

Always read this first. It's the run's final word.

### Top-level shape

```json
{
  "schema_version": "gossipper_summary_v1",
  "tool_version": "<build version>",
  "start_time": "<RFC3339>",
  "end_time": "<RFC3339>",
  "duration_ms": 123456,

  "total_calls": 1000,
  "successful_calls": 987,
  "failed_calls": 13,
  "success_ratio": 0.987,
  "retransmits": 4,

  "failures": {
    "timeout": 8,
    "unexpected_sip": 3,
    "transport_error": 1,
    "parse_error": 0,
    "scenario_error": 0,
    "cancelled": 1
  },

  "latencies": {
    "call_length": { "min_ms": ..., "max_ms": ..., "avg_ms": ..., "stddev_ms": ..., "buckets": {...} },
    "invite_rtt":  { ... },
    "<custom_rtd_name>": { ... }
  },

  "counters": {
    "<counter_name_from_xml>": 1000
  },

  "media": { ... },          // see below
  "health":  { ... },        // present when any -health_* flag set
  "findings": [ ... ]        // human-readable threshold breach notes
}
```

### Failure classification vocabulary (shared with OTLP)

| Class | Means |
|---|---|
| `timeout` | Expected recv did not arrive within `-recv_timeout_ms` (or `-recv_bye_timeout_ms` for BYE) |
| `unexpected_sip` | Received SIP message that didn't match current recv AND `_unexp.main` label not present (or fallback also failed) |
| `transport_error` | Socket-level failure (connection refused, reset, TLS handshake failure) |
| `parse_error` | SIP message malformed beyond parser tolerance |
| `scenario_error` | Action failed (divide-by-zero, missing variable, bad XML semantics caught at runtime) |
| `cancelled` | Run terminated externally (SIGINT, `-timeout_global`, API stop) while call was active |

These six classes are exhaustive — every failed call lands in exactly one.
The analyze skill's first job is to read this breakdown.

### Latency buckets

Each named latency entry has `min_ms`, `max_ms`, `avg_ms`, `stddev_ms`, and
a `buckets` map (histogram). Built-in entries:

- `call_length` — total call duration from first send to terminal recv.
- `invite_rtt` — INVITE → first response RTT.

Plus one entry per `rtd="name"` / `start_rtd="name"` pair declared in the
scenario XML. Naming is the build skill's responsibility; analyze just reads.

### XML counters

Any `<send>`/`<recv>`/`<nop>` with `counter="name"` aggregates into
`counters.<name>`. Use these for execution-path verification (e.g. how
many calls actually went through the auth branch vs the no-auth branch).

### `media.*` sub-object

Present when the scenario uses RTP / RTCP. Audit the following fields
specifically — they're the meat of media verdicts:

| Field | Meaning |
|---|---|
| `rtcp_reception_reports` | Count of RFC 3550 RR blocks received |
| `rtcp_max_fraction_lost` | 0..1, worst single-RR fraction-lost observed |
| `rtcp_max_jitter_ts` | **RTP timestamp units, NOT milliseconds.** Worst jitter from any RR |
| `rtcp_avg_jitter_ts` | Mean jitter, RTP TS units |
| `rtcp_min_jitter_ts` | Best, RTP TS units |
| `media_calls_with_rtp_received` | Count of calls where at least one RTP packet arrived |
| `per_call_min_rtp_packets_received` | Worst per-call RTP packet count across run |
| `rtp_recv_max_cumulative_lost` | RFC 3550 cumulative_lost (from RR), worst |
| `rtp_recv_interarrival_jitter_peak_ts` | Interarrival jitter peak, RTP TS units |

**Critical gotcha**: `rtcp_*_jitter_ts` values are in RTP timestamp units,
not ms. Conversion is per-codec — for 8 kHz audio (PCMU/PCMA/G722/iLBC)
divide by 8 for ms; for 90 kHz (H264) divide by 90; for 48 kHz (OPUS)
divide by 48. The analyze skill must know the negotiated codec to translate.

### `health` + `findings` blocks

Present only when `-health_*` flags were set on the run. `health.passed`
is the overall verdict. `findings[]` is a human-readable list of which
thresholds breached and by how much. Exit code 2 corresponds to
`health.passed == false`.

If `-health_*` was not set, `health` is absent — analyze must apply its
own thresholds against the raw counters.

## Trace CSV — locked contracts

These three headers are committed to be stable across minor versions per
`docs/trace-schema-contract.md`. Parse columns by name, not position
(safer against future additive columns).

### `*_stats.log` (cumulative + interval)

```
timestamp,elapsed_ms,total_calls,success_calls,failed_calls,active_calls,success_ratio,calls_per_second,retransmits,timeouts,avg_call_ms,call_stddev_ms,avg_invite_ms,invite_stddev_ms,rtp_packets_sent,rtp_packets_received,rtcp_sender_reports,rtcp_receiver_reports,rtcp_packets_received,failure_timeout,failure_unexpected_sip,failure_transport_error,failure_parse_error,failure_scenario_error,failure_cancelled,interval_ms,interval_calls_per_second,delta_total_calls,delta_success_calls,delta_failed_calls,delta_retransmits,delta_timeouts,delta_rtp_packets_sent,delta_rtp_packets_received,delta_rtcp_sender_reports,delta_rtcp_receiver_reports,delta_rtcp_packets_received,delta_failure_timeout,delta_failure_unexpected_sip,delta_failure_transport_error,delta_failure_parse_error,delta_failure_scenario_error,delta_failure_cancelled
```

Cadence: every `-fd` seconds. Each row is a snapshot — cumulative columns
plus matching `delta_*` per-interval columns. Use cumulative for final-state
verdicts; use `delta_*` for time-series analysis (rate spikes, failure
bursts, jitter ramps).

### `*_rtt.log` (per-call RTT samples)

```
timestamp,call,name,value_ms
```

One row per measured `rtd` timer per call. `name` is the timer label from
the scenario XML (`invite`, or any custom `rtd="..."` name). `call` is
the call number (matches `[call_number]` keyword). Flush cadence is
`-rtt_freq` completed calls; tail flushed on shutdown.

For latency percentiles or per-call diagnostics, this CSV is the right
source — the summary JSON only has aggregate stats.

### `*_screen.log` (TUI screen snapshots)

```
timestamp,total_calls,success_calls,failed_calls,active_calls,success_ratio,calls_per_second,interval_ms,interval_calls_per_second,avg_call_ms,avg_invite_ms,retransmits,timeouts,failure_timeout,failure_unexpected_sip
```

Cadence: `-fd` seconds; final row on shutdown; `SIGUSR1` forces a snapshot.
Subset of `*_stats.log` — useful when you want a smaller column set or
when only `-trace_screen` was enabled.

**No legacy alias columns.** External adapters (if older tools expect
SIPp-style headers) must translate column names themselves.

## Trace CSV — not contracted

These exist but their column layout may evolve. Treat as supplementary;
parse defensively.

| File | Content | Use case |
|---|---|---|
| `*_counts.log` | Per-scenario-step `sent`/`recv`/`unexp` totals | Verify scenario flow distribution |
| `*_short.log` | Compact per-message log: ts, direction, proto, summary, Call-ID | Quick Call-ID correlation |
| `*_error_codes.log` | Unexpected SIP response codes + what was expected | Triage `unexpected_sip` failures |

## Per-call records JSONL (`gossipper_call_record_v1`)

Enabled via `-call_records_jsonl <path>`. One JSON object per finished
call, one per line. Schema version in each line:

```json
{"schema_version":"gossipper_call_record_v1","call_id":"...","call_number":...,"result":"success","start_time":"...","end_time":"...","duration_ms":...,"rtds":{...},"counters":{...},"media":{...},...}
```

**The field list isn't enumerated in docs at audit time** — `docs/summary-json.md`
references the schema name but not its full shape. The analyze skill must
inventory it from a sample file on first encounter:

```
head -1 calls.jsonl | jq 'keys_unsorted'
```

Expected fields (inferred from related schemas, verify before relying):
`schema_version`, `call_id`, `call_number`, `result` (same six classes
as failures), `start_time`, `end_time`, `duration_ms`, named RTD timers,
named counters, `media.*` (per-call subset of run-level media fields),
SIP `from`/`to`/`request_uri` for correlation.

For per-call ClickHouse ETL into qryn or a custom store, this is the
right source — one row per call with full context.

## Human-readable traces

| File | Content | When to read |
|---|---|---|
| `*_msg.log` (from `-message_file`) | Full SIP send/recv text | Debugging unexpected_sip / parse_error |
| `*_err.log` (from `-error_file`) | Unexpected SIP + runtime errors | Triage failures |
| `*_logs.log` (from `-log_file`) | Output of XML `<log>` actions in scenarios | Scenario-author-emitted breadcrumbs |

These aren't structured. The analyze skill reads them as context when
the summary JSON or call records aren't enough to explain a failure.

## OTLP event stream

Enabled via `-log_otel_endpoint`, `-log_file_jsonl`, or `-log_stdout`.
Same Event objects fan out to all configured sinks. Ring buffer with
drop-oldest on overflow (counted).

### Event shape

```go
type Event struct {
  Time  time.Time
  Level Level                  // info | debug | warn | error
  Kind  string
  Msg   string
  Attrs map[string]any
}
```

### Kind enum (verbatim from `docs/event-logging.md`)

| Kind | Level | Notable attrs |
|---|---|---|
| `engine.started` | info | `total_calls`, `rate` |
| `engine.stopped` | info | `total_calls`, `successful`, `failed`, `dropped_logs` |
| `call.started` | info | `call_id`, `call_num` |
| `call.ended` | info | `call_id`, `call_num`, `result`, `duration_ms` |
| `sip.send` | info | `call_id`, `call_num`, `src_ip`, `src_port`, `dst_ip`, `dst_port`, `transport`, `sip.method`, `sip.status`, `sip.reason` |
| `sip.recv` | info | same as `sip.send` |
| `sip.unexpected` | warn | `expected`, `sip.method`, `sip.status`, `sip.reason` |
| `auth` | info | `username`, `realm`, `algorithm`, `qop`, `challenge.status`, `result` |
| `timeout` | warn | `command.index`, `expected`, `timeout_ms`, `source` |
| `action.log` | info | Msg carries XML `<log>` text |
| `error` | error | `error.kind` + human Msg |

`call.ended.result` is the same six-class enum used in summary JSON
`failures` and per-call `result` fields. Identical vocabulary across
all three surfaces.

### Resource attributes

OTel resource defaults: `service.name=gossipper`, `service.version=<build>`,
`gossipper.role=client|server`. Custom additions via `-log_attr k=v`
(e.g. `self_tag=NYC02`, `peer_tag=NYC01`, `run_id=...`). The analyze
skill should expect these as the cross-run correlation handles.

### Buffer behavior

`-log_buffer_size <n>` (default 16384). On overflow, drop-oldest with a
counter exposed in `engine.stopped.dropped_logs`. If `dropped_logs > 0`
in a run, the OTLP stream is incomplete — flag this in findings; the
summary JSON is still authoritative.

## HEP3 mirror to HOMER / qryn

Enabled via `-hep_addr <host:port>` (HOMER default 9060/UDP). Use a
distinctive `-hep_capture_id` per synthetic generator so HEP records
are filterable from production traffic.

### What gets mirrored

- **SIP signaling**: every send/recv as HEP3 type 1 (SIP). Standard fields
  populated; correlatable in HOMER via Call-ID, From-tag, To-tag, time
  window.
- **Aggregate RTCP**, every 5 seconds:
  - `-hep_raw_rtcp` → binary RTCP SR on HEP type 5.
  - `-hep_homer_lake_rtcp` → JSON RTCP body on HEP type 5 (preferred for
    qryn / Homer-Lake ClickHouse indexing). Takes precedence if both set.
- **Media reports** when `-send_media_report` is set (short JSON 0x22/0x24/0x64
  via `mediasink` extension when registered).

### What is NOT mirrored

- Packet-level RTP. Deferred per `docs/media-roadmap.md`.
- Packet-level RTCP (only 5-second aggregates).
- WAV recordings, summary JSON, OTLP events — those are local outputs.

### Correlation strategy

The analyze skill correlates synthetic gossipper traffic against
production HEP from heplify in two ways:

1. **By `hep_capture_id`** — filter to (or away from) the synthetic
   generator. Production heplify uses different capture IDs.
2. **By Call-ID** — gossipper's Call-IDs are distinctive; can be used as
   a positive filter for synthetic, or as a negative filter for production.
3. **By time window + endpoint** — synthetic runs in known windows against
   known target IPs.

Cross-stack correlation goes through the gigapipe-mcp-js layer once that's
in place — this skill points at what to query, not how to query qryn directly.

## Health threshold mechanics

Set via `-health_*` flags on the run. Evaluated when summary finalizes;
breach → exit code 2 and `health.passed: false`.

| Flag | Compared against | Pass condition |
|---|---|---|
| `-health_min_success_ratio <0..1>` | `success_ratio` | `>= threshold` |
| `-health_max_failed_calls <n>` | `failed_calls` | `< threshold` (0 = any failure fails) |
| `-health_max_timeouts <n>` | `failures.timeout` | `<= threshold` |
| `-health_max_rtcp_fraction_lost <0..1>` | `media.rtcp_max_fraction_lost` | `<= threshold` |
| `-health_max_rtcp_jitter_ts <int>` | `media.rtcp_max_jitter_ts` | `<= threshold` (RTP TS units) |
| `-health_min_rtp_packets_recv <n>` | total RTP packets received | `>= threshold` |
| `-health_min_rtp_packets_recv_per_call <n>` | `media.per_call_min_rtp_packets_received` | `>= threshold` |

The analyze skill's role is to:
1. Decide threshold values appropriate to the use case.
2. Pass them to gossipper-run (which wires them as `-health_*`).
3. After the run, read `health.passed` + `findings[]` from summary JSON.
4. If `-health_*` was NOT set, apply thresholds to raw counters
   post-hoc — same logic, different layer.

## Exit code semantics

| Code | Meaning |
|---|---|
| `0` | Success, OR `-list-aliases` invoked |
| `1` | Generic error: parse / runtime / transport / scenario |
| `2` | Health threshold breach (`health.passed: false`) |

The analyze skill needs the exit code + summary JSON together. Exit 1
with no summary JSON means the run never reached the summary stage —
read `*_err.log` for context. Exit 2 always has a summary JSON with
`health` and `findings` populated.

## HTML / PDF reports

- `-summary_html PATH` — standalone offline HTML rendered at end of run.
- `gossipper report-html -in summary.json -out report.html` — rebuild
  from a saved summary.
- `gossipper summary-to-pdf -in report.html -out report.pdf` — needs
  Chromium in `$PATH` or `-tags pdf` build.

For automated analysis, parse the summary JSON. The HTML/PDF is for
human consumption (post-mortem reports, scheduled emails).

## Live API surfaces (for streaming analysis)

For real-time monitoring during a run, the analyze skill can subscribe
to either:

- `GET /api/v1/stats` (poll, e.g. every 5s) — returns same shape as a
  summary JSON snapshot at that moment.
- `GET /api/v1/live` (WebSocket) — JSON frames every ~750ms with
  `stats`/`control`/`transports`/`ts` keys.

These aren't formally contracted but the shape closely mirrors summary
JSON. Use for live dashboards or autonomous control loops; final verdicts
still come from the summary JSON at end-of-run.

## Analysis workflow

1. **Exit code first.** 0/1/2 tells you whether to expect a summary JSON
   and what its `health.passed` should be.
2. **Summary JSON next.** Read in this order:
   - `total_calls` / `success_ratio` — basic verdict.
   - `failures.*` — which class dominates? That's the lead.
   - `latencies.invite_rtt.*` and any custom `rtd` — signaling timing.
   - `media.*` — only if scenario uses RTP. Check
     `rtcp_max_fraction_lost`, `rtcp_max_jitter_ts` (convert to ms via
     codec clock!), `per_call_min_rtp_packets_received`.
   - `counters.*` — verify execution paths matched expectations.
   - `health.passed` + `findings[]` — final verdict if thresholds set.
3. **Drill into trace CSVs** if summary numbers raise questions:
   - `*_rtt.log` for per-call latency distribution / percentiles.
   - `*_stats.log` for time-series (when did failures spike?).
   - `*_error_codes.log` for `unexpected_sip` breakdown.
4. **Per-call records JSONL** for individual-call diagnostics — find
   the failed calls by `result != "success"` and pull their Call-IDs.
5. **Cross-correlate to production HEP** in HOMER/qryn using Call-IDs
   from step 4 and the run's `hep_capture_id`. This is where this skill
   hands off to the gigapipe-mcp-js layer for queries against the broader
   stack.
6. **Read `*_msg.log` / `*_err.log`** only when steps 1–5 don't explain
   the failure — these are last-resort context, not primary signal.

## Analyze-specific gotchas

- **`rtcp_*_jitter_ts` is RTP timestamp units, not ms.** Always note the
  codec when interpreting. PCMU/PCMA/G722/iLBC at 8 kHz: divide by 8.
  OPUS at 48 kHz: divide by 48. H264 at 90 kHz: divide by 90.
- **`max_failed_calls: 0` means "any failure fails health"** — not "unlimited
  failures allowed." Same logic as a strict pass/fail gate.
- **`dropped_logs > 0` in `engine.stopped`** means OTLP buffer overflowed.
  Stream is incomplete; rely on summary JSON for final counters.
- **Built-in `-sn uac/uas` scenarios don't emit named `rtd` timers** by
  default — only `invite_rtt` and `call_length`. Custom timers require
  custom XML.
- **No packet-level RTP/RTCP in HEP.** For per-packet analysis (e.g.
  loss bursts), use local PCAP via `heplify` on the same host, NOT
  gossipper's HEP mirror.
- **Failure class `cancelled` is not necessarily an error** — `-timeout_global`
  or SIGINT during a soak produces it. Distinguish from real failures by
  looking at when it occurred (end-of-run = expected, mid-run = real).
- **`unexpected_sip` after `_unexp.main` jumps may still classify as
  `success`** if the fallback path completes the call. The fallback exists
  to recover, not to fail loudly.
- **TLS handshake failures classify as `transport_error`**, not auth or
  scenario. Don't look in `auth` events for them — check `*_err.log`.
- **Summary JSON is written at end-of-run only.** If the process is
  killed hard (SIGKILL), there's no summary. SIGINT triggers drain
  + summary write; use that for orderly shutdown.

## Boundary with gigapipe-mcp-js

This skill produces structured findings about a synthetic run. It does
**not** query the broader observability stack. When findings need to be
cross-referenced against production traffic — "did this synthetic call
also fail for real users?" — that's a question for gigapipe-mcp-js,
using the Call-IDs and time windows this skill surfaces.

In the autonomous observability use case:
- Analyze skill produces a verdict per run.
- A controller (separate from the skill) decides whether to escalate to
  gigapipe-mcp-js for correlation against production HEP.
- The skill does not call gigapipe-mcp-js itself.
