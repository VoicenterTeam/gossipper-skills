# Gossipper Skills — Build Plan

Three conversations, one per skill. Build in dependency order:
build → run → analyze. Each conversation produces one Anthropic Skill
ready to load into Claude Code (or any Claude surface that supports skills).

## Why this order

- **build** is most contained — pure XML authoring, no runtime needed.
  Validated against XML schema and (optionally) a loopback smoke run
  against `gossipper -sn uas`.
- **run** needs scenarios to drive — bundled `testdata/scenarios/` files
  serve as test fodder. Having the build skill ready means run can also
  be tested with skill-produced output.
- **analyze** needs run outputs to interpret — bundled summary JSONs or
  outputs from the run skill serve as test fodder.

The chain is build → run → analyze, but each skill is independently
testable with available bundled artifacts. Order can flex if needed.

## Conversation 1: gossipper-build

**Goal:** Anthropic Skill that helps a DevOps engineer author valid
Gossipper XML scenarios.

**Read:** `00`, `01`, `02-build-skill-reference.md`.

**Produce:** `SKILL.md` (frontmatter + procedural body) plus supporting
files (XML schema cheatsheet, example library subset, validation hints).

**Validation:** ask the skill to produce 2–3 scenarios covering UAC,
REGISTER with digest auth, and 3PCC master. Parse outputs as XML.
Optionally smoke-run against `gossipper -sf out.xml -sn uas` loopback.

**Done when:** skill produces valid XML for the three patterns above,
output parses cleanly, frontmatter triggers on natural authoring requests.

**Out of scope:** running scenarios, picking transport/rate, interpreting outputs.

## Conversation 2: gossipper-run

**Goal:** Anthropic Skill that helps a DevOps engineer invoke gossipper
correctly — CLI form for one-shot, run-profile JSON for long-running,
hybrid composite for multi-engine.

**Read:** `00`, `01`, `03-run-skill-reference.md`. Plus the gossipper-build
skill if available.

**Produce:** `SKILL.md` plus supporting files (CLI template library,
run-profile JSON templates, systemd unit examples).

**Validation:** ask the skill to construct invocations for: local UAC
one-shot, systemd-managed management mode, hybrid composite, Cowork
scheduled soak with HEP + OTLP wired. Verify against `gossipper -h`
and `gossipper server -h`.

**Done when:** skill produces correct invocations for the four patterns
above, knows when to use CLI vs JSON vs hybrid, wires `-health_*` correctly
when given threshold values.

**Out of scope:** authoring scenarios, interpreting summary JSON beyond exit code.

## Conversation 3: gossipper-analyze

**Goal:** Anthropic Skill that interprets Gossipper outputs and produces
structured findings — failure classification, latency verdicts, media
quality verdicts, correlation pointers for HOMER/qryn.

**Read:** `00`, `01`, `04-analyze-skill-reference.md`.

**Critical first step:** capture a real `gossipper_call_record_v1` sample
to verify the inferred field list. The reference doc flags this schema
as not fully enumerated upstream.

**Produce:** `SKILL.md` plus supporting files (summary-JSON parser snippets,
CSV column lookups, RTP-TS-to-ms conversion table by codec, findings-report
template).

**Validation:** feed 2–3 canned summary JSONs (clean pass, health breach,
media-quality failure). Verify findings match expected verdicts.

**Done when:** skill classifies failures into the six-class vocabulary
correctly, converts `rtcp_*_jitter_ts` to ms using the right codec clock,
produces findings that point at Call-IDs + time windows for follow-up
qryn queries without attempting those queries itself, flags data-quality
concerns like `dropped_logs > 0`.

**Out of scope:** running scenarios, writing scenarios, querying
gigapipe-mcp-js directly.

## After all three

The skills together form the personal SIP debugger assistant. The next
architectural layer — autonomous observability that loops build → run →
analyze on a schedule and escalates findings via gigapipe-mcp-js — is
separate work, not a fourth skill.

When Gossipper releases a new version, the affected reference doc needs
a delta-audit before that skill is rebuilt.
