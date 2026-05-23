# Gossipper Skills — Responsibility Boundaries

This document defines the three skills being built around the Gossipper SIP load
generator (sipcapture/gossipper @ 0.1.41) and locks the boundary between them.
Every future conversation that builds one of these skills must respect these
boundaries.

## Purpose of this skill family

Give Voicenter DevOps engineers a personal SIP debugger assistant driven by
Claude Code locally, and later by Cowork for scheduled autonomous runs. Long
term, the same skills feed an autonomous synthetic SIP observability system
that produces signals into the GigaPipe/ClickHouse + Grafana stack alongside
production HEP traffic from heplify/HOMER.

## The three skills

### gossipper-build — scenario authoring

**Owns:** producing Gossipper-compatible XML scenarios (and companion
injection CSVs when used).

**Inputs:**
- A call-flow intent (UAC vs UAS, register/invite/options/bye sequence,
  expected response codes, auth requirements, media expectations, branching,
  retries, timing).
- Optional: an existing scenario to modify, a PCAP to convert (gossipper has
  `pcap2scenario`), or a SIPp scenario to port.

**Outputs:**
- One or more `.xml` scenario files conforming to Gossipper's incremental SIPp
  compatibility matrix.
- Companion injection files where referenced.
- A short readme/header in each scenario explaining intent and any partial-
  support features used.

**Knowledge it carries:**
- XML scenario top-level structure (`scenario`, `Global`, `User`, `init`,
  `send`, `recv`, `pause`, `nop`, `label`, `timewait`, `sendCmd`, `recvCmd`).
- Every action and attribute, including support status (supported / partial /
  stub) per `docs/compatibility.md`.
- All template keywords, especially the ones with non-obvious semantics
  (`[tdmmap]` stub, `[sipp_version]` rendering, auth keyword behavior).
- Transport mode `-t` implications on what the scenario can rely on
  (e.g. `setdest` only on shared-socket UDP).
- Media/RTP capabilities and the codec table — what's a real RTP stream vs
  raw PCAP forward vs synthetic.
- The bundled `testdata/scenarios/` library as a reference corpus.

**Does NOT own:**
- Running scenarios. Build never invokes the binary, never chooses rate or
  transport, never picks output flags.
- Interpreting outputs.
- Deployment, packaging, systemd, the HTTP API, or 3PCC peer coordination
  (3PCC scenario XML yes; peer file and process orchestration no).

**Handoff to gossipper-run:** scenario file path(s) + optional injection CSV
path(s) + the scenario's intended role (UAC or UAS) and any required
template variables.

---

### gossipper-run — scenario execution

**Owns:** invoking gossipper and managing the running process.

**Inputs:**
- A scenario file (from gossipper-build, from testdata, or already authored).
- Execution parameters: target (`-rsa`), bind (`-i`/`-p`), transport (`-t`),
  rate (`-r`, `-rp`, ramp flags), volume (`-m`, `-l`), soak (`-timeout_global`).
- Observability wiring: HEP target, OTLP endpoint, trace file paths, summary
  JSON path, call-records JSONL path.
- Deployment context: one-shot CLI, long-running `gossipper server -config`,
  systemd unit, or hybrid composite with multiple engines.

**Outputs:**
- A correctly formed gossipper invocation (CLI form or run-profile JSON).
- A running process or scheduled job.
- The set of output artifact paths the analyze skill will consume.
- Exit code interpretation at the operational level (0 / 1 / 2).

**Knowledge it carries:**
- Every CLI flag and group from `internal/cli/config.go`, including the
  parser quirks (`-m 0` must be explicit, `-fd` auto-enables `-trace_stat`,
  `-t s1/sn` does not enable TLS despite the "s" prefix).
- Subcommand routing (`shell`, `tui`, `server`, `auth`, `pcap2scenario`,
  `report-html`, `summary-to-pdf`, `ui`/`worker`).
- Run-profile JSON: both aliased and flat forms, merge order, role
  inference, composite `server` + `clients[]` shape.
- Signals (`SIGINT` drain, `SIGUSR1` screen snapshot).
- HTTP management API (`/api/v1/*` and `/api/v2/*` when `-ui_data_dir` is set):
  scenario hot-reload, rate/pause control, dynamic UAC clients, live WS.
- Deployment patterns: systemd units, package layout under
  `/usr/local/gossipper/`, default ports, no published Docker image.
- 3PCC peer coordination.

**Does NOT own:**
- Writing scenarios. If the scenario needs to change, run hands back to build.
- Interpreting summary JSON beyond pass/fail at exit code level.
- Defining health thresholds or what "good" looks like — it can set
  `-health_*` flags when asked, but the threshold values come from the
  analyze skill or directly from the user.
- Parsing trace CSVs or call records.

**Handoff to gossipper-analyze:** the set of output paths produced by the
run + the run's correlation identifiers (`-hep_capture_id`, OTLP resource
attrs like `self_tag`, log attrs).

---

### gossipper-analyze — output interpretation

**Owns:** turning gossipper's output artifacts into structured findings.

**Inputs:**
- Summary JSON (`schema_version: gossipper_summary_v1`).
- Trace CSVs with the contracted headers (`*_stats.log`, `*_rtt.log`,
  `*_screen.log`) plus the non-contracted ones (`*_counts.log`,
  `*_short.log`, `*_error_codes.log`).
- Call records JSONL (`schema_version: gossipper_call_record_v1`).
- Message and error trace files (human-readable).
- OTLP event stream (the documented `Kind` enum).
- HEP3 traffic mirrored into HOMER/qryn — Call-ID is the join key.

**Outputs:**
- A classified findings report: failure-class breakdown (timeout /
  unexpected_sip / transport_error / parse_error / scenario_error /
  cancelled), latency verdicts, media-quality verdicts (RTCP loss/jitter,
  per-call RTP packet floors), health-threshold pass/fail.
- Correlation pointers into the SIPCAPTURE/qryn stack — which Call-IDs to
  look up, which `hep_capture_id` filtered, which time window.
- A go/no-go signal for the autonomous observability use case, with the
  contributing factors.

**Knowledge it carries:**
- `gossipper_summary_v1` field set, including the `media.*` sub-object and
  the gotcha that `rtcp_*_jitter_ts` is in RTP timestamp units, not ms.
- The locked trace CSV headers (verbatim, from `docs/trace-schema-contract.md`).
- `gossipper_call_record_v1` shape and how to inventory it from a sample.
- OTLP event Kind enum and the result-classification vocabulary shared with
  summary JSON.
- HEP3 mirror semantics: SIP-only by default, aggregate RTCP every 5s,
  no packet-level RTP mirror.
- Exit code 2 = health threshold breach when summary finalizes.
- How synthetic gossipper traffic correlates against heplify-produced
  production HEP records in HOMER/qryn ClickHouse.

**Does NOT own:**
- Running scenarios or changing runtime parameters.
- Writing scenarios.
- Querying the GigaPipe MCP itself (that's the separate gigapipe-mcp-js
  observability layer). Analyze points at what to query; it does not
  replace the MCP.

**Handoff to next iteration:** findings either inform build (scenario needs
adjustment), run (parameters/timing/transport need adjustment), or escalate
to a human / autonomous controller (production-side incident, not a
synthetic-traffic issue).

---

## Cross-cutting conventions

- **Source of truth:** Gossipper @ 0.1.41 on `main`. When a future version
  changes a flag or schema, the affected skill's reference doc is updated
  before the skill itself.
- **Contractually stable surfaces** (per `docs/trace-schema-contract.md` and
  `docs/summary-json.md`): summary JSON schema_version string, call-record
  schema_version string, and the three contracted CSV headers. Build and
  run produce against these; analyze consumes against these.
- **No skill calls another skill.** Coordination happens at the agent /
  conversation level, not inside the skills. A skill is a pure capability.
- **Each skill is independently testable.** Build can be validated by parsing
  its output against the XML schema. Run can be validated by `--help`-style
  smoke runs. Analyze can be validated against canned summary JSONs.
- **Gotcha awareness is shared.** Every skill knows the same list of
  pre-1.0 limitations (no Prometheus exporter, no Docker image, empty
  Issues tab, `[tdmmap]` stub, `setdest` partial). Each skill applies the
  subset relevant to its domain.

## What this skill family is NOT

- It is not the GigaPipe/qryn MCP. That observability layer queries the
  existing production stack. These skills produce and interpret synthetic
  SIP traffic specifically.
- It is not a generic SIP library. It is a wrapper around the gossipper CLI
  and its output artifacts.
- It is not the autonomous observability system itself. It is the building
  block set the autonomous system will compose.
