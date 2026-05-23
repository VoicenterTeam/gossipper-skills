# Spec B — Plugin Packaging + GitHub Install

**Date:** 2026-05-23
**Status:** Design, awaiting implementation plan
**Part of:** v1.0 release-readiness program (Spec B of A/B/C)
**Depends on:** Spec A (content gap closure) must be complete before
implementation begins — restructure cements file layout and freezing
content gaps first avoids re-shuffling.

Restructures the repo so the three skills install as a single Claude
Code plugin from `github.com/VoicenterTeam/gossipper-skills` via the
standard `/plugin marketplace add` + `/plugin install` flow.

## Goal and scope

### In scope

- Directory restructure to Claude Code plugin convention
- `.claude-plugin/plugin.json` (single-plugin manifest)
- `.claude-plugin/marketplace.json` (so GitHub-based install works)
- `LICENSE` matching upstream `sipcapture/gossipper`
- `CONTRIBUTING.md`, `CHANGELOG.md`, `.gitignore`
- README rewrite with **Install** / **What you get** / **Requirements**
  / **Quick start** sections
- Git init + initial commit history + push to
  `VoicenterTeam/gossipper-skills`
- Local install smoke test (gating before declaring done)

### Out of scope

- Skill content changes (Spec A's job — Spec B treats SKILL.md as
  immutable payload)
- Validation against live Gossipper (Spec C)
- Cowork-side install path, MCP TypeScript SDK loader (still
  "untested" per `to-do.md`; v1.0 ships Claude Code install only)
- `commands/`, `agents/`, `hooks/`, MCP servers — skill-only plugin
  for v1.0
- Marketing site, blog post, Anthropic registry — Phase 5 release
  checklist work

## Workstream 1 — Repo restructure

### Target layout

```
gossipper-skills/                       # repo root
├── .claude-plugin/
│   ├── plugin.json                     # single-plugin manifest
│   └── marketplace.json                # GitHub install entry point
├── .gitignore
├── LICENSE                             # matches upstream gossipper
├── README.md                           # user-facing
├── CONTRIBUTING.md
├── CHANGELOG.md                        # starts at 0.1.0
├── skills/
│   ├── gossipper-build/
│   │   ├── SKILL.md
│   │   ├── examples/
│   │   └── references/
│   ├── gossipper-run/
│   │   ├── SKILL.md
│   │   └── references/
│   └── gossipper-analyze/
│       ├── SKILL.md
│       ├── examples/                   # call-record-sample.jsonl from Spec A
│       └── references/
└── docs/                               # unchanged
    ├── _audit-artifacts/               # cli-help.txt, server-help.txt from Spec A
    ├── superpowers/specs/              # this doc lives here
    ├── 00-skills-responsibility.md
    ├── 01-gossipper-foundations.md
    ├── 02-build-skill-reference.md
    ├── 03-run-skill-reference.md
    ├── 04-analyze-skill-reference.md
    ├── PLAN.md
    ├── KICKOFF-PROMPT.md
    └── to-do.md
```

### Move operations

| From | To |
|---|---|
| `gossipper-build/` | `skills/gossipper-build/` |
| `gossipper-run/` | `skills/gossipper-run/` |
| `gossipper-analyze/` | `skills/gossipper-analyze/` |

Use `git mv` for blame preservation once git is initialized.

### Cross-reference scan

Before moving, run
`grep -rn "gossipper-build\|gossipper-run\|gossipper-analyze" .` to
find any intra-repo path references in skill bodies. Skills per the
README don't call each other, so this should be a clean grep — but
verify and rewrite any references to relative paths under the new
layout.

## Workstream 2 — Manifests

### `.claude-plugin/plugin.json`

```json
{
  "name": "gossipper",
  "version": "0.1.0",
  "description": "Three skills for SIP load testing with SIPCAPTURE Gossipper: author scenarios (build), invoke gossipper (run), interpret outputs (analyze).",
  "author": {
    "name": "Voicenter",
    "url": "https://github.com/VoicenterTeam"
  },
  "homepage": "https://github.com/VoicenterTeam/gossipper-skills",
  "repository": "https://github.com/VoicenterTeam/gossipper-skills",
  "license": "<SPDX id of LICENSE file>",
  "keywords": ["sip", "voip", "load-testing", "gossipper", "sipcapture"],
  "gossipperVersion": "0.1.60-rtcpmuxpatch2"
}
```

Notes:
- `name: gossipper` is the user-facing install name
- `version: 0.1.0` — plugin version, independent of upstream pin
- `gossipperVersion: 0.1.60-rtcpmuxpatch2` — custom extension documenting the
  Voicenter patch build pin (matches the version-maintenance section in `to-do.md`)
- No `skills` array — Claude Code auto-discovers `skills/*/SKILL.md`
- Verify exact required vs optional fields against current Claude
  Code plugin docs during implementation; the shape above is intent,
  not literal final JSON

### `.claude-plugin/marketplace.json`

```json
{
  "name": "voicenter",
  "owner": {
    "name": "Voicenter",
    "url": "https://github.com/VoicenterTeam"
  },
  "plugins": [
    {
      "name": "gossipper",
      "source": "./",
      "description": "SIP load testing with SIPCAPTURE Gossipper — build, run, analyze."
    }
  ]
}
```

Notes:
- Marketplace name `voicenter` becomes the suffix in
  `/plugin install gossipper@voicenter`
- `source: "./"` — same repo; plugin manifest at `./.claude-plugin/plugin.json`
- Forward-looking: future Voicenter plugins extend `plugins[]` — same
  marketplace, more entries

### End-user install commands

```
/plugin marketplace add VoicenterTeam/gossipper-skills
/plugin install gossipper@voicenter
```

## Workstream 3 — License + repo hygiene

### LICENSE procedure

1. Detect upstream license:
   `curl -s https://api.github.com/repos/sipcapture/gossipper/license | jq -r .license.spdx_id`
2. **If permissive** (MIT / Apache-2.0 / BSD-*): copy standard SPDX
   text into `LICENSE`. Copyright line:
   `Copyright (c) 2026 Voicenter Team`.
3. **If copyleft** (AGPL-3.0 / GPL-3.0): copy upstream license text
   verbatim. Accepts the downstream re-licensing constraint
   intentionally.
4. **If no LICENSE upstream or unusual**: stop, surface to user for
   decision before committing. Do not silently pick a different
   license.
5. Record SPDX identifier in `plugin.json`'s `license` field.

### CONTRIBUTING.md

Minimal, ~30 lines, three sections:

- **Reporting issues** — link to GitHub Issues tab on
  `VoicenterTeam/gossipper-skills`. Distinguish from upstream Gossipper
  bugs (which go to SIPCAPTURE community channels per `to-do.md`).
- **Suggesting skill changes** — skill content is built against
  `docs/0X-*-skill-reference.md` audit docs; substantive changes
  should reference those.
- **Version pinning policy** — skills are pinned to a specific
  Gossipper version (`gossipperVersion` in `plugin.json`). Upstream
  version bumps trigger a delta-audit of the affected reference doc
  before rebuilding that skill.

### CHANGELOG.md

Keep-a-changelog format. Initial entry:

```markdown
# Changelog

## [0.1.0] — 2026-MM-DD
### Added
- Initial public release as Claude Code plugin.
- Three skills: gossipper-build, gossipper-run, gossipper-analyze.
- Pinned to Gossipper 0.1.60-rtcpmuxpatch2 (sipcapture/gossipper main, audited 2026-05-18).
```

Release date filled at git-tag time.

### .gitignore

Minimal — editor / OS noise plus stray capture artifacts:

```
# Editor / IDE
*.swp
.idea/
.vscode/

# OS
.DS_Store
Thumbs.db

# Local capture artifacts (real fixtures go under skills/gossipper-analyze/examples/)
/*.jsonl
/tmp/
```

Avoid over-ignoring — test fixtures committed under
`skills/gossipper-analyze/examples/` must remain committable.

## Workstream 4 — README rewrite

Current `README.md` is internal/architectural — good content, wrong
audience for a public plugin. Rewrite layered: **install first,
internals last**.

### Target structure

```markdown
# gossipper-skills

[one-paragraph tagline]

## Install

\`\`\`
/plugin marketplace add VoicenterTeam/gossipper-skills
/plugin install gossipper@voicenter
\`\`\`

That's it. Three skills become available in your Claude Code session.

## What you get

| Skill | Use when |
|---|---|
| `gossipper-build` | Author a SIP scenario (XML) — UAC, REGISTER+digest, 3PCC, port from SIPp, convert from PCAP. |
| `gossipper-run` | Invoke gossipper — pick transport/rate/output flags, wire HEP+OTLP, manage long-running jobs. |
| `gossipper-analyze` | Interpret gossipper output — classification, threshold proposals, correlation pointers for HOMER/qryn. |

Workflow: build → run → analyze. Skills are independently usable.

## Requirements

- Claude Code (any version supporting plugin install)
- Gossipper 0.1.60-rtcpmuxpatch2 (skills pinned to this version)
- For analyze: read access to filesystem holding `calls.jsonl` / summary JSONs

## Quick start

[3 short copy-paste prompt examples — one per skill]

## How it works

[Boundaries section — retained from current README]
[Repository layout — updated for new structure]

## Known gaps + roadmap

See `docs/to-do.md`.

## Contributing

See `CONTRIBUTING.md`.

## License

[SPDX identifier]. See `LICENSE`.
```

### Key edits from current README

- Add **Install** as first content section after the tagline
- Add **Quick start** with concrete copy-paste prompts — biggest
  missing piece for first-time users
- Demote **How it works** (boundaries + layout) below user-facing
  content
- Drop the "Loading the skills" section about untested loaders
  (Cowork, MCP SDK) — out of scope for v1.0; can return in a later
  release

## Workstream 5 — Git init + GitHub push + smoke test

### Git init sequence

Repo is not yet a git repo. Clean shot at initial-commit shape.
Proposed sequence:

1. Init in current pre-restructure state:
   `git init && git add . && git commit -m "Initial import: pre-restructure"`.
   Baseline for diffing Spec A + Spec B against the starting point.
2. Apply Spec A changes as one or more focused commits.
3. Apply Spec B restructure as a sequence of focused commits:
   - `chore: move skills to skills/ subdirectory` (use `git mv`)
   - `feat: add .claude-plugin/ manifests`
   - `chore: add LICENSE, CONTRIBUTING, CHANGELOG, .gitignore`
   - `docs: rewrite README for public plugin install`
4. Tag `v0.1.0` on the final commit.

**Alternative:** squash all of the above into a single `v0.1.0`
initial-import commit if Voicenter prefers not to publish pre-plugin
internal history. Implementation-time call by the user.

### GitHub repo creation

- Create `github.com/VoicenterTeam/gossipper-skills`: public, no
  template, no auto-README/LICENSE (we provide them).
- `git remote add origin git@github.com:VoicenterTeam/gossipper-skills.git`
- `git push -u origin main && git push --tags`
- Repo settings: Issues enabled (CONTRIBUTING.md points users there);
  Wiki disabled (docs live in-repo); Discussions optional.

### Local install smoke test — gating for done

In a fresh Claude Code session (ideally on a different machine):

```
/plugin marketplace add VoicenterTeam/gossipper-skills
/plugin install gossipper@voicenter
```

Verify:

1. `/plugin` lists `gossipper` as installed.
2. All three skills appear in the available-skills list.
3. Invoking each skill loads without path-resolution errors (skills
   can find their own `references/` and `examples/` siblings).
4. One smoke prompt per skill — e.g., ask `gossipper-build` for a
   vanilla UAC scenario. Output should look sane. **This is depth-1
   sanity, not full validation** — full validation is Spec C.

If any smoke step fails: do not tag or announce; iterate on the
manifests until install works cleanly.

## Overall Done-when

1. `grep -rn "gossipper-build\|gossipper-run\|gossipper-analyze" .`
   shows no broken intra-repo path references after restructure.
2. `/plugin marketplace add VoicenterTeam/gossipper-skills` succeeds
   against the published repo from a fresh session.
3. `/plugin install gossipper@voicenter` succeeds; all three skills
   discoverable.
4. `LICENSE`, `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md`,
   `.gitignore`, `.claude-plugin/plugin.json`,
   `.claude-plugin/marketplace.json` all present and committed.
5. `v0.1.0` git tag pushed.
6. One smoke prompt per skill returns a sane response.

## Risks

| Risk | Mitigation |
|---|---|
| Claude Code plugin manifest schema fields differ from what's sketched | Implementation starts by reading current Claude Code plugin docs and adjusting `plugin.json` / `marketplace.json` to actual spec |
| Upstream Gossipper license is incompatible with public release | Workstream 3 procedure flags this for user decision before committing |
| Restructure breaks skill cross-refs we didn't catch in grep | Pre-restructure grep + smoke test catches; revert path is `git revert` since each restructure commit is focused |
| `VoicenterTeam` org admin doesn't permit a new public repo | User-side blocker — confirm repo-creation permission before push |
| Plugin install resolves but skills don't load due to layout mismatch | Smoke test step 3 catches; iterate on `skills/` location and manifest before announce |
