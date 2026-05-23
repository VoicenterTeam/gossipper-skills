# Contributing to gossipper-skills

Thanks for your interest. This is a small project; the contribution
surface is narrow but well-defined.

## Reporting issues

File bugs or feature requests in the [GitHub Issues tab](https://github.com/VoicenterTeam/gossipper-skills/issues).

**Scope check before filing:**

- **Upstream Gossipper bugs** (the binary itself crashes, emits wrong
  data, has flag bugs) → report to SIPCAPTURE community channels, not
  here. We track skill content, not Gossipper internals.
- **Skill bugs** (wrong field name, stale flag enumeration, missing
  guidance, broken example) → file here.
- **New scenarios / patterns / triage recipes** worth adding → file
  here as a feature request first; we'll align on shape before you
  draft.

## Suggesting skill changes

Skill content is built against the per-skill audit docs in `docs/`
(`02-build-skill-reference.md`, `03-run-skill-reference.md`,
`04-analyze-skill-reference.md`). Substantive changes should reference
those.

When opening a PR:

1. Note the upstream Gossipper version you verified against (current
   pin: see `.claude-plugin/plugin.json` `gossipperVersion`).
2. If your change is driven by drift from the pinned version, attach
   the relevant `gossipper -h` / `gossipper sipp -h` excerpts as
   evidence in the PR body.
3. Keep each PR scoped to one skill (or one cross-cutting concern).

## Version pinning policy

Skills are pinned to a specific Gossipper version via
`.claude-plugin/plugin.json` `gossipperVersion`. When upstream releases
a new Gossipper version:

1. Capture fresh `gossipper -h` / `gossipper sipp -h` /
   `gossipper server -h` under `docs/_audit-artifacts/`.
2. Delta-audit the affected reference doc in `docs/`.
3. Update affected SKILL.md / `references/*.md` files.
4. Bump `gossipperVersion` in `plugin.json` and document the bump
   in `CHANGELOG.md`.
5. Re-run the per-skill validation cycle (see
   `docs/superpowers/specs/2026-05-23-validation-harness-design.md`).
