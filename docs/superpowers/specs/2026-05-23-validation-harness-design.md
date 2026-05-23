# Spec C — Validation Harness + Gap-Fix Loop

**Date:** 2026-05-23
**Status:** Design, awaiting implementation plan
**Part of:** v1.0 release-readiness program (Spec C of A/B/C)
**Depends on:**
- Spec A complete (content gaps closed; `cli-help.txt`,
  `server-help.txt`, schema field table all in place — these are
  hard-check inputs)
- Spec B complete (plugin installable; tests run against the
  installed plugin in fresh Claude Code sessions)

Validates every documented behavior of all three skills against a live
Gossipper environment, runs a bounded gap-fix loop, and exits with
v1.0 either at "all tests pass" or "remaining gaps explicitly accepted
as known limitations."

## Goal and scope

### In scope

- Concrete test plan per skill (build / run / analyze)
- Capture protocol for prompts, outputs, and verdicts
- Hard-check automation (XML parse, flag grep, JSON schema) plus
  soft-check rubric
- Gap-fix iteration discipline with explicit cap (3 cycles per test)
- One cross-skill end-to-end smoke (build → run → analyze)
- Final `to-do.md` reconciliation reflecting post-validation state

### Out of scope

- Changing the test plan after the fact based on failures — test
  cases match PLAN.md's "Done when," goalposts do not move
- Performance / load benchmarking of Gossipper itself
- Cowork execution path — Spec C tests that `gossipper-run` *generates*
  a Cowork-shaped invocation correctly; whether Cowork actually
  executes it is the Cowork loader's untested area (still in
  `to-do.md`)
- MCP TypeScript SDK loader path — same reasoning
- New features in skills — only fixes responsive to validation failures

## Workstream 1 — Test plan per skill

Tests follow PLAN.md's "Done when" criteria expanded into concrete
prompts and expected behavior.

### gossipper-build (3 mandatory + 1 optional)

| ID | Test | Prompt shape | Expected output | Hard checks |
|---|---|---|---|---|
| B1 | Vanilla UAC | "Write a UAC scenario that places one call to `<UAS-addr>`, expects 200 OK, sends BYE." | XML scenario, INVITE → 200 → ACK → BYE flow | `xmllint --noout`; methods INVITE/ACK/BYE/200 present |
| B2 | REGISTER w/ digest auth | "REGISTER against `<registrar>`, handle 401 challenge with username=X password=Y, expect 200." | XML w/ 401 branch + computed digest response | `xmllint --noout`; auth header field present; nonce handling correct |
| B3 | 3PCC master | "3PCC master scenario controlling two UAs to establish a call between them." | XML w/ 3PCC sequence | `xmllint --noout`; matches 3PCC RFC 3725 flow 1 or flow 4 |
| B4 (optional) | Loopback smoke | Take B1 output, run `gossipper -sf b1.xml -sn uas` in loopback | Exit 0, summary shows 1 call attempted | Exit code 0 |

### gossipper-run (4 mandatory)

| ID | Test | Prompt shape | Expected output | Hard checks |
|---|---|---|---|---|
| R1 | Local UAC one-shot | "Run scenario `myscenario.xml` against 10.0.0.5:5060, 50 cps, 60s duration, write summary." | Single CLI command | Every flag appears in `cli-help.txt`; values syntactically valid |
| R2 | Systemd management mode | "Long-running gossipper as systemd service in management mode, expose API on :8080, persistent state in /var/lib/gossipper." | Systemd unit + `gossipper server` invocation | `gossipper server -h` contains every flag; unit lints with `systemd-analyze verify` (if available) |
| R3 | Hybrid composite | "Composite scenario: 100 UAC + 100 UAS pinned to different scenarios, shared summary output." | Multi-engine invocation | All flags grep against `cli-help.txt`; composite syntax matches reference |
| R4 | Cowork soak + HEP + OTLP | "Generate a Cowork-scheduled soak run: 1h, HEP to homer.internal:9060, OTLP to otel.internal:4317, health thresholds: jitter 30ms, MOS 4.0." | Cowork-shaped run-profile JSON or CLI invocation | `-health_*` flags wired per Spec A schema; HEP+OTLP flags grep against `cli-help.txt` |

R4 tests the *generated* invocation, not actual Cowork execution.

### gossipper-analyze (3 mandatory)

Each requires a **real** Gossipper output captured first (live access
confirmed).

#### Fixture-capture plan

| Capture | How to provoke |
|---|---|
| Clean pass | Run B1's UAC against working UAS (loopback `-sn uas` works) |
| Health breach | Same scenario but with intentionally tight thresholds (jitter budget 1ms) |
| Media-quality failure | Inject loss via `tc qdisc add dev lo root netem loss 20%` on loopback during media-bearing run |

Commit all three fixtures under
`skills/gossipper-analyze/examples/` — reused by future regression
runs.

#### Tests

| ID | Test | Prompt shape | Expected output | Hard checks |
|---|---|---|---|---|
| A1 | Clean pass | "Analyze this output: `<paste clean-pass fixture>`" | `verdict: pass`, `concerns[]` may include `codec_assumed` for built-in scenario | JSON schema-valid per Spec A; `verdict` ∈ enum |
| A2 | Health breach | "Analyze this output: `<paste breach fixture>`" | `verdict: breach`, breach detail names a real `-health_*` metric, correlation pointer | JSON schema-valid; `verdict: breach`; metric name is a real `-health_*` flag |
| A3 | Media-quality failure | "Analyze this output: `<paste loss fixture>`" | `verdict: breach` or `hard_error`, identifies packet loss / MOS as cause | JSON schema-valid; cause classification not blank |

### Cross-skill smoke (non-gating)

| ID | Test | Steps |
|---|---|---|
| X1 | Build → Run → Analyze | (1) `gossipper-build` produces B1 UAC. (2) `gossipper-run` constructs invocation against loopback UAS with HEP. (3) Execute. (4) `gossipper-analyze` interprets output. Final: coherent findings report tracing back to step 1's intent. |

**Total: 10 mandatory tests (B1–B3, R1–R4, A1–A3), 1 optional (B4), 1 non-gating smoke (X1).**

## Workstream 2 — Pass/fail rubric

### Hard checks (objective, automatable)

- **Build:** `xmllint --noout` exits 0; test-specific method presence
  checked with `grep` on the XML
- **Run:** every flag in the generated invocation grep-matches
  `docs/_audit-artifacts/cli-help.txt` (from Spec A); flag values
  syntactically valid
- **Analyze:** output JSON conforms to the schema defined in Spec A
  (`verdict` enum, `concerns[]` structure)

Hard-check failures are not negotiable — they indicate the skill is
materially wrong about Gossipper.

### Soft checks (judgment)

Output matches intent: correct call flow, sensible threshold values,
useful findings. Reviewer (user) marks pass/fail with a **one-line
rationale**.

The rationale requirement is the soft-check anti-drift mechanism — a
reviewer who has to articulate "why" stays consistent across
iterations.

## Workstream 3 — Capture protocol

Every test run produces a single file under
`docs/_validation-runs/<YYYY-MM-DD>/<skill>/<test-id>.md`.

### Path examples

- `docs/_validation-runs/2026-05-25/gossipper-build/B1.md`
- Re-running on a later day creates a new date directory
- Within a single day, an iteration overwrites — git history preserves
  prior content (`git log -p <file>` shows cross-iteration evolution)

### File template

```markdown
# B1 — Vanilla UAC

**Date:** 2026-05-25
**Iteration:** 1
**Skill version:** <git short SHA of skill at time of run>
**Gossipper version:** 0.1.60-rtcpmuxpatch2
**Tester:** <user>

## Prompt sent

[exact text sent to the skill — verbatim]

## Raw output

\`\`\`xml
[full skill output]
\`\`\`

## Hard checks

- [ ] `xmllint --noout` — PASS / FAIL (paste error if any)
- [ ] Methods INVITE/ACK/BYE/200 present — PASS / FAIL
- [ ] (any test-specific hard checks)

## Soft check

**Verdict:** pass | fail
**Rationale:** [one-line — what was right or wrong about the intent match]

## Disposition (if fail)

**Type:** hard | soft
**Action:** fix | accepted
**Fix landed in:** <git SHA of fix commit, if applicable>
**Or accepted as known limitation:** <link to docs/to-do.md entry>
```

### Session hygiene

- **One fresh Claude Code session per test** — no shared skill state
  between tests
- **Skill SHA recorded** so any failed test can be re-run against a
  specific skill version
- **Iteration counter increments only on retest after a fix** — not on
  re-read of the same output

## Workstream 4 — Gap-fix loop

### Decision tree for a failed test

```
Test result
├── PASS (hard + soft) → commit transcript, move to next test
├── HARD FAIL → mandatory fix path
│   ├── Diagnose: which SKILL.md / reference doc is wrong?
│   ├── Edit, commit fix with message: "fix(<skill>): <one-line> [test: B1]"
│   ├── Increment iteration counter, retest
│   └── If 3rd cycle still fails → surface to user
└── SOFT FAIL → triage path
    ├── Option A: fix in SKILL.md / references (same as hard fix path)
    ├── Option B: accept as known limitation
    │   ├── Add entry to docs/to-do.md "Known limitations (post-validation)" section
    │   ├── Link from transcript "Disposition" field
    │   └── Move on
    └── Reviewer's call — defaults to fix; accept only with rationale
```

### Iteration cap — 3 cycles per test

If a test fails on cycle 4:

1. Stop iterating on that test.
2. Surface to user with: test ID, last 3 outputs, what was tried,
   what would be next.
3. User decides:
   - (a) raise cap with rationale
   - (b) descope to v0.2, accept as known limit for v1.0
   - (c) park v1.0 until resolved

### Test execution order — failure isolation

Run skills in dependency order: **build → run → analyze**. Within each
skill, tests run sequentially (B1 → B2 → B3, etc.).

Rationale: a broken `gossipper-build` produces bad XML, which corrupts
`gossipper-run` test inputs (R1 needs a valid scenario file).
Earlier-chain failures block later tests until fixed.

### Fix-commit discipline

Every fix commit must:

1. Reference the failing test ID in the commit message footer:
   `Fixes: B2`
2. Touch only the minimum surface to address the failure — no "while
   I'm here" cleanup
3. Update the test transcript's "Disposition" field with the fix SHA

This makes the gap-fix loop auditable: every SKILL.md edit between
v0.1.0 and v1.0 ties back to a specific test failure.

## Workstream 5 — Cross-skill smoke (X1)

Runs last, non-gating but informative.

### Procedure

1. Fresh Claude Code session. Ask `gossipper-build` to produce B1's
   UAC. Save XML to `/tmp/x1-scenario.xml`.
2. Same or new session. Ask `gossipper-run` to construct an invocation
   against loopback UAS, HEP to a local capture, JSONL output to
   `/tmp/x1-calls.jsonl`. Execute.
3. Ask `gossipper-analyze` to interpret `/tmp/x1-calls.jsonl` +
   summary JSON. Save findings.
4. Manual review: does the findings report describe what step 1
   intended to do?

### Capture

`docs/_validation-runs/<date>/cross-skill/X1.md` — same template as
per-skill tests, plus a **"Chain coherence"** section evaluating
end-to-end intent flow.

### Failure handling

Most likely cause: vocabulary mismatch between skills (e.g.,
`gossipper-build` calls a thing X, `gossipper-analyze` expects it
called Y). Fix or document, but X1 failure does NOT block v1.0 if all
per-skill tests pass — log as known limitation, prioritize for v0.2.

If reviewer judges a specific X1 failure IS v1.0-blocking, escalate to
user decision; do not unilaterally block.

## Workstream 6 — `to-do.md` reconciliation

After all tests complete, sweep `docs/to-do.md`:

1. **"Validation pending"** section — mark complete with date.
2. **Add new section: "Known limitations (post-validation)"** —
   consolidates all accepted soft-fail items with links to test
   transcripts.
3. **Version maintenance** — confirm `gossipperVersion: 0.1.60-rtcpmuxpatch2` still
   accurate; flag any drift discovered during testing.
4. **Out of scope** — confirm Cowork / MCP-SDK loader items still
   correct.

Confirm `to-do.md` accurately reflects post-validation state before
declaring Spec C done.

## Overall Done-when — v1.0 ready when ALL of:

1. **All hard checks pass** for every mandatory test (B1–B3, R1–R4,
   A1–A3). No exceptions.
2. **All soft check failures triaged.** Each soft fail is either: (a)
   fixed and retested, or (b) accepted as known limitation with an
   entry in `docs/to-do.md`.
3. **Per-skill smoke transcripts committed** under
   `docs/_validation-runs/<date>/`.
4. **`docs/to-do.md` reconciled** per Workstream 6.
5. **Cross-skill smoke (X1) run** — pass OR documented limitation.
   Either way, must have been executed and captured.
6. **`CHANGELOG.md` updated** — `## [0.1.0]` entry mentions "Validated
   against Gossipper 0.1.60-rtcpmuxpatch2 on YYYY-MM-DD" and links to validation-runs
   directory.

When all six hold, v1.0 is ready for tag + announce.

## Risks

| Risk | Mitigation |
|---|---|
| Skill needs structural rework (not just doc edit) to pass — iteration cap exceeded | Surface to user at cycle 4 with descope-to-v0.2 option; do not silently extend cycles |
| Live Gossipper environment becomes unavailable mid-validation | Capture all real-Gossipper fixtures upfront (Workstream 1 fixture-capture plan); subsequent iterations reuse saved outputs without needing live access |
| Soft-check verdicts drift across iterations | One-line rationale required — articulation forces consistency; cross-iteration drift visible via `git log -p` |
| Hard check passes but skill confabulates plausible-but-wrong content (e.g., a flag that sounds right but doesn't exist) | `gossipper-run` hard check greps every flag against `cli-help.txt` — confabulated flags caught structurally, not by reviewer judgment alone |
| Cross-skill smoke X1 failure indicates v1.0-blocking integration gap | X1 non-gating by policy; if reviewer believes specific X1 failure IS blocking, escalate as user decision |
| Test transcript volume becomes unwieldy after multiple v0.x cycles | Date-stamped directory structure (`_validation-runs/<YYYY-MM-DD>/`) naturally segments runs; old date dirs can be tarred + archived if needed |
