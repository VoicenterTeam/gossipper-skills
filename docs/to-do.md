# To-do

What's known to be missing or pending in the gossipper-skills repo.
Last updated: 2026-05-25.

## Validation pending

The three skills were built against reference docs (`02-*`, `03-*`,
`04-*`), not against live Gossipper output. Validation as defined in
`PLAN.md`:

- **gossipper-build** — ask the skill to produce 2–3 scenarios
  (vanilla UAC, REGISTER with digest auth, 3PCC master). Parse outputs
  as XML. Optionally loopback smoke-run against
  `gossipper -sf out.xml -sn uas`. Done when: output XML parses
  cleanly and matches intent.

- **gossipper-run** — ask the skill to construct invocations for:
  local UAC one-shot, systemd-managed management mode, hybrid
  composite, Cowork-scheduled soak with HEP + OTLP wired. Verify
  against `gossipper -h` and `gossipper server -h`. Done when:
  invocations correct for the four patterns, `-health_*` wires
  correctly when threshold values supplied.

- **gossipper-analyze** — feed 2–3 summary JSONs (clean pass, health
  breach, media-quality failure). Verify findings match expected
  verdicts: failure classification, codec → ms conversion, threshold
  proposals, correlation pointers. **Strong preference: real
  gossipper output rather than synthetic JSONs** — synthetic
  validation catches consistency, not correctness.

## Known unresolved items in reference docs

### `[partial — verify against audit doc]` markers — RESOLVED 2026-05-25

All 5 markers in `skills/gossipper-run/references/cli-reference.md` resolved
against live `gossipper sipp -h` / `gossipper server -h` output
(captured under `docs/_audit-artifacts/`). Drift discovered during
resolution recorded in `cli-reference.md` "Audit drift discovered
2026-05-25" section. Major findings:

- Architecture: Gossipper 0.1.60 uses subcommands
  (`gossipper sipp`, `gossipper server`, `gossipper profile`, etc.);
  audit doc treated it as flat CLI. Most SIPp-style flags require the
  `gossipper sipp` prefix.
- `ui` / `worker` are not subcommands in 0.1.60 — they were
  forward-looking terms in the 0.1.41 CHANGELOG that did not
  crystallize.
- Health flag set drifted: 3 audit-claimed flags absent, 3 new ones
  added.

### Schema gap — RESOLVED 2026-05-25

`gossipper_call_record_v1` field list enumerated in
`skills/gossipper-analyze/references/output-schema-reference.md` from real
fixtures committed under `skills/gossipper-analyze/examples/call-record-*.jsonl`
(success-with-media, success-signaling-only, failure shapes). Live
schema differs from prior audit speculation — see "Analyze content
correction" below.

### Analyze content correction — RESOLVED 2026-05-25 (scope expansion from original spec)

Schema enumeration surfaced material drift between the 0.1.41 audit
content and the 0.1.60-rtcpmuxpatch2 live binary. Corrections applied
to `skills/gossipper-analyze/SKILL.md`, `references/patterns.md`, and
`references/output-schema-reference.md`:

- Per-call records use `success: bool` + `error: string` (not the
  speculated `result: enum`). Six-class failure vocabulary now
  documented as derived-via-error-string-regex, not binary-native.
- Media field names are PascalCase in call-record context
  (`media.RTCPMaxJitter`), snake_case in summary context
  (`media.rtcp_max_jitter_ts`). Both surfaces use RTP timestamp units
  for jitter.
- Summary JSON has no `failures.*` per-class breakdown — only `timeouts`
  as a top-level aggregate. Per-call parse required for breakdown.
- Summary latency fields are in nanoseconds, not ms.
- Audit-claimed fields not present in live binary: `result`,
  `start_time`, `end_time`, `from`, `to`, `request_uri`,
  `latencies.invite_rtt` (real path: `invite_rtt`),
  `engine.stopped.dropped_logs` (OTLP-only signal, not in summary).

## Open design questions — RESOLVED 2026-05-25

- **Codec default for `-sn uac/uas` runs:** PCMU at 8000 Hz, 20 ms
  ptime, applied silently to built-in scenarios. Override via
  `codec=<name>` analyze-time hint, or `codec_assumption` field in
  the run-profile JSON. Custom scenarios still prompt. Documented in
  `skills/gossipper-analyze/SKILL.md` "Codec inference rules" subsection.
- **Findings-report severity vocabulary:** kept three-tier
  (`pass | breach | hard_error`); added structured `concerns[]` field
  for soft signals. `severity` values are `info | notice`. Initial
  trigger codes: `jitter_variance_high`, `retransmit_present`,
  `codec_assumed`, `partial_data`, `unclassified_failures`.
  Documented in `skills/gossipper-analyze/SKILL.md` "Concerns schema"
  section.

## Out of scope (separate work)

- **Autonomous observability** — looping build → run → analyze on a
  schedule and escalating findings. Per `PLAN.md`, this is the next
  architectural layer above the skills, not a fourth skill.
- **Downstream HOMER/qryn query layer** — the three skills surface
  correlation handles; the actual queries happen elsewhere.

## Version maintenance

- All three skills pinned to **Gossipper 0.1.60-rtcpmuxpatch2**
  (Voicenter patch build; original audit 2026-05-18 against 0.1.41,
  pin bumped + re-validated 2026-05-25).
- Audit artifacts committed under `docs/_audit-artifacts/`:
  `cli-help.txt`, `sipp-help.txt`, `server-help.txt`, plus partial
  captures for `profile`, `pcap2scenario`, `report-html`, `server ui`.
- Real call-record fixtures committed under
  `skills/gossipper-analyze/examples/` for future regression detection.
- When upstream releases a new version, delta-audit the affected
  reference doc in `docs/` before rebuilding that skill.
- Empty GitHub Issues tab at audit time — bugs flow through SIPCAPTURE
  community channels, not as GitHub signal.

## Skill loader / packaging

Untested:
- Loading the three skills into Claude Code as a skill set.
- Loading into Cowork for scheduled execution.
- Loading into custom agents via the MCP TypeScript SDK.

Confirm directory layout matches whatever loader is being used.
Current layout follows Anthropic Skill convention:
`<skill-name>/SKILL.md` at the root of each skill, with `references/`
and `examples/` as siblings.
