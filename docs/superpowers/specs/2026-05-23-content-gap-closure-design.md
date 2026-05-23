# Spec A — Content Gap Closure

**Date:** 2026-05-23
**Status:** Design, awaiting implementation plan
**Part of:** v1.0 release-readiness program (Spec A of A/B/C)

Closes all known content gaps in the gossipper-skills repo so that v1.0
ships with no `[partial]`, `TBD`, or schema-incomplete markers in
user-facing skill files.

## Goal and scope

### In scope

- 5 `[partial — verify against audit doc]` markers in
  `gossipper-run/references/cli-reference.md`
- `gossipper_call_record_v1` field-list TODO (referenced from both
  `gossipper-analyze/SKILL.md` and the schema reference)
- PCMU/8kHz codec default + override path in `gossipper-analyze/SKILL.md`
- `concerns[]` field schema in the findings-report template
- One committed call-record fixture (real, redacted) — ideally three
  shapes (success-with-media, success-signaling-only, failure)

### Out of scope (covered elsewhere)

- Plugin packaging / repo restructuring → Spec B
- End-to-end validation per skill → Spec C
- Autonomous observability, downstream HOMER/qryn query layer (per
  `to-do.md` "Out of scope")
- Re-auditing skill content beyond drift discovery — pin is being bumped to 0.1.60-rtcpmuxpatch2 (Voicenter patch build) as a label change, but a full content re-audit against the new version is out of scope. Drift discovered during Workstream 1 is documented; comprehensive re-audit is a future cycle.

## Workstream 1 — `[partial]` marker resolution

### Procedure

1. Capture live ground truth in one shot from the live Gossipper box:
   ```
   gossipper -h > /tmp/cli-help.txt
   gossipper server -h > /tmp/server-help.txt
   ```
   Commit both to `docs/_audit-artifacts/` for traceability.
2. For each of the 5 markers, edit
   `gossipper-run/references/cli-reference.md` in place. Strip the
   `[partial]` tag and rewrite the block from two sources:
   - **Primary, authoritative:** `gossipper -h` / `gossipper server -h`
   - **Secondary, for wording and examples:** the audit doc in `docs/`
3. If the two disagree, **live output wins**. Record the discrepancy
   in a new section `## Audit drift discovered 2026-05-23` at the
   bottom of `cli-reference.md` — one line per drift.

### Marker checklist

| # | Block | Live source | Audit source |
|---|---|---|---|
| 1 | TLS flags | `gossipper -h` | `docs/03-run-skill-reference.md` |
| 2 | `-rtp_*` flags | `gossipper -h` | `docs/03-run-skill-reference.md` |
| 3 | `-health_*` flags | `gossipper -h` | `docs/04-analyze-skill-reference.md` |
| 4 | HTTP mgmt API (`/api/v1/*`, `/api/v2/*`) | `gossipper server -h` + `curl` against running server if needed | `docs/03-run-skill-reference.md` |
| 5 | `ui` / `worker` sub-flags | `gossipper server -h ui` / `gossipper server -h worker` (verify subcommand help form) | `docs/03-run-skill-reference.md` |

Marker #4 is the highest drift risk — flag help often does not enumerate
HTTP endpoints, so a brief `curl` confirmation against a running server
may be required.

### Done when

- Zero `[partial]` markers in `cli-reference.md`
- `gossipper -h` and `gossipper server -h` outputs committed under
  `docs/_audit-artifacts/`
- Drift notes (if any) recorded in `cli-reference.md`

## Workstream 2 — Schema gap closure

### Capture procedure

1. Pick the smallest scenario exercising the call-record path — the
   bundled UAC built-in is sufficient:
   ```
   gossipper -sn uac -calls 1 -calls_file /tmp/calls.jsonl
   ```
   Exact flag name verified against `gossipper -h` first.
2. Inspect a single record:
   ```
   head -1 /tmp/calls.jsonl | jq 'keys_unsorted'
   head -1 /tmp/calls.jsonl | jq .   # for value-shape inspection
   ```
3. Commit one redacted record (IPs, timestamps, call-IDs replaced with
   placeholders) as
   `gossipper-analyze/examples/call-record-sample.jsonl`. This becomes
   test fodder for Spec C as well.

### Where the field list goes

- **Primary location:** `gossipper-analyze/references/output-schema-reference.md`
  (verify exact path during implementation — may differ slightly)
- **Format:** table with columns `field | type | unit | example | notes`
- **`unit` column is load-bearing** for the analyze skill's codec→ms
  math (RTP ticks vs ms vs ns)
- **Cross-reference from `gossipper-analyze/SKILL.md`:** replace the
  existing "run `keys_unsorted` to inventory" pointer with a direct
  link to the enumerated table. Keep the recipe in a "schema-drift
  detection" subsection for future maintenance.

### Edge-case fixtures

Capture multiple call shapes — fields present/absent vary:

- **Success with media** — RTP/RTCP populated (richest schema, likely
  superset)
- **Success signaling-only** — no media leg (signaling-only fields)
- **Failure** — UAS unreachable / timeout (failure-mode fields)

If all three can't be captured in one session, do success-with-media
first and document the others as "shape not yet verified, see capture
recipe" in the schema reference.

### Done when

- `gossipper_call_record_v1` TODO marker removed
- Field table populated with types and units
- At least one (ideally three) committed fixture records, redacted
- `SKILL.md` updated to point at the table

## Workstream 3 — Design-question encoding

### 3a. PCMU/8kHz default for built-in scenarios

Edit `gossipper-analyze/SKILL.md` where it currently prompts for codec.
New behavior:

- **Detection rule:** if run was invoked with `-sn uac` or `-sn uas`
  (built-in scenario, no `-sf <file>`), analyze assumes **PCMU,
  8000 Hz sample rate, 20 ms ptime** without prompting.
- **Override path:** user passes `codec=<g711a|g722|...>` as an
  analyze-time hint, or annotates the run-profile JSON with a
  `codec_assumption` field. Documented in the SKILL body, not buried
  in references.
- **Custom scenarios (`-sf`):** behavior unchanged — analyze still
  prompts because SDP may carry anything. The default does NOT apply
  to user-authored scenarios.
- **Findings report:** assumed codec recorded in `inputs` section so a
  reader can see what was assumed. This is metadata, not a concern
  (no warning emitted).

### 3b. `concerns[]` field schema

Verdict stays `pass | breach | hard_error`. Add a top-level
`concerns[]` array alongside the verdict:

```json
{
  "verdict": "pass",
  "concerns": [
    {
      "code": "jitter_variance_high",
      "severity": "info",
      "message": "Jitter mean 8ms (within 30ms budget) but stddev 12ms — high variance",
      "metric": {"name": "jitter_stddev_ms", "value": 12, "threshold": null}
    }
  ]
}
```

**Initial trigger conditions** (minimal — set can grow):

| Code | When |
|---|---|
| `jitter_variance_high` | Jitter mean within budget but stddev > 50% of mean |
| `retransmit_present` | Any signaling retransmits, even if call completed |
| `codec_assumed` | 3a kicked in — surfaces the assumption in concerns for grep-ability |
| `partial_data` | Summary JSON missing fields the schema expects |

**Severity values:** `info` and `notice` only. Anything that should
fail a run goes into `verdict: breach`, not `concerns[]`. Keeps the
verdict / concerns separation crisp.

### Done when

- `SKILL.md` documents both 3a behavior and 3b schema
- Findings-report template shows `concerns[]` with at least one
  example per trigger code
- Trigger conditions enumerated in a "Concerns reference" subsection

## Overall Done-when

Spec A is complete when ALL of:

1. `grep -r "\[partial" gossipper-run/ gossipper-analyze/ gossipper-build/`
   returns zero matches.
2. `grep -rn "TBD\|TODO" gossipper-*/` shows no markers in user-facing
   skill files (audit-artifact docs may still carry notes).
3. `gossipper-analyze/references/output-schema-reference.md` carries an
   enumerated field table for `gossipper_call_record_v1` — no
   `keys_unsorted` placeholder.
4. `gossipper-analyze/examples/call-record-sample.jsonl` exists,
   committed, redacted.
5. `gossipper-analyze/SKILL.md` documents PCMU/8kHz default + override
   path.
6. `gossipper-analyze/SKILL.md` + findings-report template document
   `concerns[]` schema with examples.
7. `docs/_audit-artifacts/cli-help.txt` and
   `docs/_audit-artifacts/server-help.txt` committed.
8. `docs/to-do.md` updated — "Known unresolved items in reference
   docs" and "Open design questions" sections marked resolved with
   date 2026-05-23. "Validation pending" stays (Spec C's job).

### Manual smoke check (recommended, not gating)

Load `gossipper-analyze` skill into a Claude Code session, feed the
new sample call record, ask for analysis. Confirm it reads the schema
table and does not ask for codec when scenario is built-in.

## Risks

| Risk | Mitigation |
|---|---|
| Live `gossipper -h` reveals flags missing from BOTH audit and cli-reference | Drift section captures these as additions — surfacing is a feature, not a regression |
| Call-record fixture stale after upstream schema change | Documented in `to-do.md` version-maintenance; `keys_unsorted` recipe kept as drift-detection tool |
| Sub-command help form (`gossipper server -h ui` vs `gossipper server ui -h`) unknown until tried | Try both during marker #5 work; document the actual form alongside the resolved block |

## Sequencing

Within Spec A: Workstream 2 first (live capture also informs Workstream
1's ground truth and may surface fixture-related design wrinkles), then
1, then 3. All three should fit a single implementation session.

Across specs: Spec A → Spec B → Spec C, per parent program. Spec B
should not begin until Spec A's done-when criteria all pass — schema
gap + `[partial]` markers must close before plugin packaging cements
the file layout.
