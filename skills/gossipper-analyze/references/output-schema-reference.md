# Output Schema Reference

All Gossipper output channels, schemas, and parse hints. Pinned to Gossipper 0.1.60-rtcpmuxpatch2.

Contractually stable surfaces (per `docs/trace-schema-contract.md` and `docs/summary-json.md`):
- Summary JSON — `schema_version: "gossipper_summary_v1"`
- Per-call records JSONL — `schema_version: "gossipper_call_record_v1"`
- Three named trace CSV headers — verbatim columns locked

Everything else may evolve between minor versions. Parse defensively.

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
| HEP3 mirror | `-hep_addr <host:port>` | SIP signaling + 5s RTCP aggregates |
| WAV per-call recordings | `-record_wav_dir <dir>` or `exec rtp_record` | 16-bit PCM 8 kHz |
| Summary HTML / PDF | `-summary_html`, `summary-to-pdf` subcmd | Derived from summary JSON |
| Stats API (live) | `GET /api/v1/stats`, `/api/v1/live` WS | Same shape as summary JSON snapshot |

Three are contractually stable; treat those as primary. Rest is supplementary.

## `gossipper_summary_v1` — summary JSON

Always read this first. It's the run's final word, written at end-of-run. Written only on clean shutdown (SIGINT, scheduled stop, finite call count reached). SIGKILL produces no summary JSON.

### Top-level shape

```json
{
  "schema_version": "gossipper_summary_v1",
  "tool_version": "<build version>",
  "started_at": "<RFC3339>",
  "finished_at": "<RFC3339>",
  "duration": 4005147642,

  "total_calls": 1000,
  "success_calls": 987,
  "failed_calls": 13,
  "active_calls": 0,
  "success_ratio": 0.987,
  "calls_per_second": 0.25,
  "retransmits": 4,
  "timeouts": 8,
  "average_call_latency": 3002711970,
  "average_invite_rtt": 1112071,

  "call_length": { ... },
  "invite_rtt":  { ... },

  "media":    { ... },
  "health":   { ... },
  "findings": [ ... ]
}
```

**Note:** `average_call_latency`, `average_invite_rtt`, and the numeric values inside `call_length` / `invite_rtt` are in **nanoseconds**. Divide by 1 000 000 to get milliseconds.

There is no `failures.*` per-class breakdown in the summary JSON. The binary does not pre-classify failures. To derive failure classes (timeout / unexpected\_sip / transport\_error / parse\_error / scenario\_error / cancelled), parse the per-call `error` string from the JSONL records using the regex table in `SKILL.md` → "Failure classification". The `timeouts` top-level scalar counts calls whose error matched the timeout pattern.

### `call_length` and `invite_rtt` objects

Both have the same shape (all numeric values in **nanoseconds**):

```json
{
  "count":   1,
  "average": 3002711970,
  "min":     3002711970,
  "max":     3002711970,
  "last":    3002711970,
  "stddev":  0,
  "buckets": [
    { "label": "le_10ms",   "count": 0 },
    { "label": "le_20ms",   "count": 0 },
    { "label": "le_50ms",   "count": 0 },
    { "label": "le_100ms",  "count": 0 },
    { "label": "le_200ms",  "count": 0 },
    { "label": "le_500ms",  "count": 0 },
    { "label": "le_1000ms", "count": 0 },
    { "label": "le_2000ms", "count": 0 },
    { "label": "le_5000ms", "count": 1 },
    { "label": "gt_5000ms", "count": 0 }
  ]
}
```

- `call_length` — total call duration from first send to terminal recv.
- `invite_rtt` — INVITE → first response RTT.

`buckets` is a histogram with bucket labels in ms (the labels describe millisecond boundaries; the stored values are still nanoseconds). Use for percentile estimates when `*_rtt.log` isn't present.

### `counters.*`

Per-counter total from any `<send>`/`<recv>`/`<nop>` with `counter="name"` in the scenario XML. Use for execution-path verification (auth branch vs no-auth branch, etc.).

Shape: `{ "<counter_name>": <int_total>, ... }`. Present only when the scenario XML declares named counters.

### `media.*` — media-quality sub-object

Present when the scenario uses RTP / RTCP. Fields verified against the live binary (`summary-clean-pass.json`):

| Field | Meaning | Unit |
|---|---|---|
| `rtp_packets_sent` | Total RTP packets sent | count |
| `rtp_octets_sent` | Total RTP payload bytes sent | bytes |
| `rtp_packets_received` | Total RTP packets received | count |
| `rtcp_sender_reports` | Total RTCP SR packets sent | count |
| `rtcp_receiver_reports` | Total RTCP RR packets received | count |
| `rtcp_packets_received` | All RTCP packets received | count |

Additional RTCP quality fields (`rtcp_max_fraction_lost`, `rtcp_max_jitter_ts`, etc.) may appear when the binary receives RTCP RR blocks. They are conditionally present and not in the clean-pass fixture; treat as optional.

### `health` + `findings`

**Present only when `-health_*` flags were set on the run.** If no health flags were configured, both `health` and the health-linked `findings` are absent from the summary JSON — apply thresholds post-hoc against raw scalars.

```json
"health": {
  "passed": false,
  "findings": ["success_ratio 0.987 < threshold 0.99"]
}
```

`findings`: array of human-readable threshold-breach descriptions (also present at top level as a summary of the run).

Exit code 2 ↔ `health.passed: false`. If `-health_*` was not set, both fields are absent — apply thresholds post-hoc against raw counters.

## `gossipper_call_record_v1` — per-call records JSONL

Enabled via `-call_records_jsonl <path>`. One JSON object per finished call, one per line.

**Field list enumerated 2026-05-25 against Gossipper 0.1.60-rtcpmuxpatch2 fixtures in `examples/call-record-*.jsonl`.** Three fixtures committed (success-with-media, success-signaling-only, failure) cover the schema's main shapes. If `schema_version` shifts upstream, re-inventory via the "Schema-drift detection" subsection below.

### Field table

| Field | Type | Unit | Example | Notes |
|---|---|---|---|---|
| `schema_version` | string | — | `gossipper_call_record_v1` | Stable identifier |
| `call_id` | string | — | `<call-id>` | SIP Call-ID; key for HEP/qryn correlation |
| `call_number` | int | — | `42` | Per-run sequence number |
| `success` | bool | — | `true` / `false` | Top-level pass/fail. Failed calls also have an `error` field. |
| `duration_ms` | int | ms | `3002` | Total call duration |
| `error` | string | — | `"sip recv: timed out after 27.997s ..."` | Present ONLY when `success: false`. Free-text human-readable cause. No structured enum — parse if classification is needed. |
| `media` | object | — | `{...}` | Always present; values default to 0 if RTP not active |
| `media.RTPPacketsSent` | int | packets | `100` | RTP packets sent. 0 if no `-rtp_send` / no media in scenario |
| `media.RTPOctetsSent` | int | bytes | `16000` | RTP payload bytes sent |
| `media.RTPPacketsReceived` | int | packets | `0` | RTP packets received |
| `media.RTCPSenderReports` | int | reports | `3` | RTCP SR count |
| `media.RTCPReceiverReports` | int | reports | `0` | RTCP RR count |
| `media.RTCPPacketsReceived` | int | packets | `0` | All RTCP packets received |
| `media.RTCPReportBlocks` | int | blocks | `0` | RTCP report blocks parsed |
| `media.RTCPMaxFractionLost` | number | 0..1 | `0` | Max RTCP fraction-lost across received RRs |
| `media.RTCPMaxJitter` | int | RTP timestamp units | `0` | RTCP max jitter — **NOT ms**; convert via codec clock (PCMU/8000 = divide by 8) |
| `media.RTCPMinJitter` | int | RTP timestamp units | `0` | Same units as MaxJitter |
| `media.RTCPJitterSum` | int | RTP timestamp units | `0` | Cumulative jitter sum across all RR samples |
| `media.RTCPJitterSamples` | int | samples | `0` | Sample count for jitter average computation |
| `media.RTPRecvMaxCumulativeLost` | int | packets | `0` | Max RTP receive cumulative loss |
| `media.RTPRecvInterarrivalJitterPeak` | int | RTP timestamp units | `0` | Peak interarrival jitter computed locally |

### Field presence by call outcome

- **Success (with or without media):** all fields above present except `error`. Media subfields populated only when RTP active; otherwise zero.
- **Failure (any cause):** `success: false`, `error` populated with a free-text reason. `media.*` subfields present but zeroed (no RTP transmitted).

Fields the audit doc inferred but the live binary does NOT emit: `result`, `start_time`, `end_time`, `from`, `to`, `request_uri`. If the analyze skill references these, it must be updated — see related tasks for analyze SKILL.md corrections.

Custom scenarios with `rtd="..."` timers or named counters may add `rtds.<name>` / `counters.<name>` fields, but built-in `uac` / `uas` scenarios do not. Verify against your specific scenario's output before relying on these.

### Schema-drift detection

If a future Gossipper version produces records whose key set differs:

```bash
diff \
  <(head -1 calls.jsonl | jq -r 'paths(scalars) | join(".")' | sort -u) \
  <(grep -oE '^\| `[A-Za-z0-9_.<>]+`' skills/gossipper-analyze/references/output-schema-reference.md | sed -E 's/^\| `//; s/`$//' | sort -u)
```

Output non-empty → schema changed. Re-run Task 2's capture procedure (see Spec A plan) and re-populate this table.

## Trace CSVs — contracted headers (locked)

These three headers are committed stable across minor versions per `docs/trace-schema-contract.md`. Parse by column name, not position. Future additive columns won't break a name-based parser.

### `*_stats.log` — cumulative + interval

```
timestamp,elapsed_ms,total_calls,success_calls,failed_calls,active_calls,success_ratio,calls_per_second,retransmits,timeouts,avg_call_ms,call_stddev_ms,avg_invite_ms,invite_stddev_ms,rtp_packets_sent,rtp_packets_received,rtcp_sender_reports,rtcp_receiver_reports,rtcp_packets_received,failure_timeout,failure_unexpected_sip,failure_transport_error,failure_parse_error,failure_scenario_error,failure_cancelled,interval_ms,interval_calls_per_second,delta_total_calls,delta_success_calls,delta_failed_calls,delta_retransmits,delta_timeouts,delta_rtp_packets_sent,delta_rtp_packets_received,delta_rtcp_sender_reports,delta_rtcp_receiver_reports,delta_rtcp_packets_received,delta_failure_timeout,delta_failure_unexpected_sip,delta_failure_transport_error,delta_failure_parse_error,delta_failure_scenario_error,delta_failure_cancelled
```

Cadence: every `-fd` seconds. Each row is a snapshot — cumulative columns plus matching `delta_*` per-interval columns.

- Cumulative columns → final-state verdicts.
- `delta_*` columns → time-series analysis (rate spikes, failure bursts, jitter ramps, "when did failures begin?").

### `*_rtt.log` — per-call RTT samples

```
timestamp,call,name,value_ms
```

One row per measured `rtd` timer per call. `name` is the timer label from the scenario XML (`invite`, or any custom `rtd="..."` name). `call` matches the `[call_number]` keyword.

Flush cadence: `-rtt_freq` completed calls; tail flushed on shutdown.

Right source for latency percentiles or per-call diagnostics — summary JSON only has aggregate stats and a coarse histogram. To compute percentiles, sort `value_ms` and pick by rank.

### `*_screen.log` — TUI screen snapshots

```
timestamp,total_calls,success_calls,failed_calls,active_calls,success_ratio,calls_per_second,interval_ms,interval_calls_per_second,avg_call_ms,avg_invite_ms,retransmits,timeouts,failure_timeout,failure_unexpected_sip
```

Cadence: `-fd` seconds; final row on shutdown; `SIGUSR1` forces a snapshot.

Subset of `*_stats.log`. Useful when only `-trace_screen` was enabled, or for a smaller column set.

**No legacy alias columns.** External adapters expecting SIPp-style headers must translate names themselves.

## Trace CSVs — not contracted

Exist but column layout may evolve. Parse defensively (use column names; tolerate added columns; warn on missing).

| File | Content | Use case |
|---|---|---|
| `*_counts.log` | Per-scenario-step `sent`/`recv`/`unexp` totals | Verify scenario flow distribution |
| `*_short.log` | Compact per-message log: ts, direction, proto, summary, Call-ID | Quick Call-ID correlation |
| `*_error_codes.log` | Unexpected SIP response codes + what was expected | Triage `unexpected_sip` failures |

## Human-readable traces

| File | From flag | Content | When to read |
|---|---|---|---|
| `*_msg.log` | `-message_file` | Full SIP send/recv text | Debug `unexpected_sip` / `parse_error` |
| `*_err.log` | `-error_file` | Unexpected SIP + runtime errors | First-read on exit 1; failure triage |
| `*_logs.log` | `-log_file` | Output of XML `<log>` actions | Scenario-author breadcrumbs |

Not structured. Read as context when summary JSON or call records don't explain a failure.

## OTLP event stream

Enabled via `-log_otel_endpoint`, `-log_file_jsonl`, or `-log_stdout`. Same Event objects fan out to all configured sinks.

Ring buffer with drop-oldest on overflow; overflow counter exposed in `engine.stopped.dropped_logs`.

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

`call.ended.result` uses the six-class vocabulary plus `success`. The binary does not pre-classify failures in the summary JSON or per-call records — this is the OTLP-only structured field. For summary/call-record analysis, derive failure class from the per-call `error` string using the regex table in `SKILL.md`.

### Resource attributes

Defaults: `service.name=gossipper`, `service.version=<build>`, `gossipper.role=client|server`.

Custom additions via `-log_attr k=v`:
- `self_tag=<id>` — primary cross-run correlation handle.
- `peer_tag=<id>`
- `run_id=<id>`

Expect `self_tag` as the OTEL-side join key into HOMER/qryn.

### Buffer behavior

`-log_buffer_size <n>` (default 16384). On overflow, drop-oldest. `engine.stopped.dropped_logs` is the counter.

If `dropped_logs > 0`, the OTLP stream is incomplete — flag in findings; summary JSON remains authoritative.

## HEP3 mirror to HOMER / qryn

Enabled via `-hep_addr <host:port>` (HOMER default 9060/UDP). Use a distinct `-hep_capture_id` per synthetic generator to filter from production heplify traffic.

### What gets mirrored

| Channel | HEP type | Condition |
|---|---|---|
| SIP signaling (send/recv) | type 1 (SIP) | Default when `-hep_addr` set |
| Binary RTCP SR | type 5 | `-hep_raw_rtcp` |
| JSON RTCP body | type 5 | `-hep_homer_lake_rtcp` (preferred for qryn / Homer-Lake ClickHouse) |
| Media report JSON | 0x22/0x24/0x64 (mediasink ext) | `-send_media_report` |

RTCP aggregated every 5 seconds. JSON form takes precedence if both raw and JSON flags set.

### What is NOT mirrored

- Packet-level RTP. Deferred per `docs/media-roadmap.md`.
- Packet-level RTCP (only 5s aggregates).
- WAV recordings, summary JSON, OTLP events — those are local outputs.

### Correlation keys

| Key | Use |
|---|---|
| `hep_capture_id` | Filter to (or away from) the synthetic generator |
| Call-ID | Gossipper Call-IDs are distinctive — positive filter for synthetic, negative for production |
| Time window + target IP | Synthetic runs in known windows against known targets |

Cross-stack correlation against production HEP happens in a separate query layer. This skill surfaces the keys; it does not run the queries.

## Live API surfaces

For real-time monitoring during a run:

| Endpoint | Method | Cadence | Shape |
|---|---|---|---|
| `/api/v1/stats` | GET (poll, e.g. 5s) | On-demand | Same shape as summary-JSON snapshot at that moment |
| `/api/v1/live` | WebSocket | ~750ms | JSON frames with `stats` / `control` / `transports` / `ts` keys |

Not formally contracted but shape closely mirrors summary JSON. Use for live dashboards or autonomous control loops. **Final verdicts still come from the summary JSON at end-of-run** — live frames are best-effort snapshots.

## HTML / PDF reports

| Tool | Input | Output | Notes |
|---|---|---|---|
| `-summary_html PATH` | (during run) | Standalone HTML | Rendered at end of run, offline |
| `gossipper report-html -in summary.json -out report.html` | Saved summary JSON | HTML | Rebuild from a saved summary |
| `gossipper summary-to-pdf -in report.html -out report.pdf` | HTML | PDF | Needs Chromium in `$PATH` or `-tags pdf` build |

For automated analysis, parse the summary JSON directly. HTML/PDF is for human consumption (post-mortems, scheduled emails).

## Exit codes

| Code | Meaning | Summary JSON state |
|---|---|---|
| `0` | Success, or `-list-aliases` invoked | Present |
| `1` | Generic error: parse / runtime / transport / scenario | Often missing — read `*_err.log` first |
| `2` | Health threshold breach (`health.passed: false`) | Always present with `health` + `findings` populated |
