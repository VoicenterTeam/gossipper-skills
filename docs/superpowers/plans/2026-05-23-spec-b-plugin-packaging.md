# Spec B — Plugin Packaging + GitHub Install Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Restructure the repo into a Claude Code plugin layout and publish v0.1.0 to `github.com/VoicenterTeam/gossipper-skills`, installable via `/plugin marketplace add VoicenterTeam/gossipper-skills` + `/plugin install gossipper@voicenter`.

**Architecture:** Five sequential workstreams. Move existing skills into `skills/`, add `.claude-plugin/` manifests (plugin.json + marketplace.json), produce repo hygiene files (LICENSE/CONTRIBUTING/CHANGELOG/.gitignore), rewrite README for end users, initialize git with focused commits, create the GitHub repo via `gh`, push, tag `v0.1.0`, and smoke-test the install path from a fresh Claude Code session.

**Tech Stack:** Bash + git + GitHub CLI (`gh`). Markdown editing. JSON for manifests.

**Spec reference:** `docs/superpowers/specs/2026-05-23-plugin-packaging-design.md`

**Pre-research summary (already verified):**
- `gh` CLI authenticated as user `voicenter` (admin of `VoicenterTeam` org); token scopes include `repo`, `workflow`, `read:org`.
- `github.com/VoicenterTeam/gossipper-skills` does NOT yet exist (verified via `gh repo view`).
- Upstream license for `sipcapture/gossipper`: **AGPL-3.0** (GitHub API reports `NOASSERTION` but the actual LICENSE file is GNU Affero GPL v3). We adopt AGPL-3.0 to match.
- Plugin manifest schema confirmed against `obra/superpowers` (a known-working plugin): `name`, `description`, `version`, `author`, `homepage`, `repository`, `license`, `keywords` are the fields used; custom fields are tolerated.
- Marketplace schema confirmed against `anthropics/claude-plugins-public`: `name`, `description`, `owner`, `plugins[]` with `name`/`description`/`author`/`category`/`source`/`homepage` per entry; `source: "./"` valid for same-repo plugin.

---

## Task 0: Pre-flight checks

**Files:** none (verification only)

- [ ] **Step 1: Confirm gh authentication and scopes**

Run:
```bash
gh auth status 2>&1 | grep -E "Logged in|Token scopes"
```
Expected: shows "Logged in to github.com account voicenter" and `Token scopes: 'gist', 'read:org', 'repo', 'workflow'`. If anything else, **STOP** and surface to user.

- [ ] **Step 2: Confirm VoicenterTeam admin status**

Run:
```bash
gh api orgs/VoicenterTeam/memberships/voicenter --jq '.role'
```
Expected: `admin`. If `member` or error, **STOP** — repo creation will likely fail.

- [ ] **Step 3: Confirm target repo doesn't exist**

Run:
```bash
gh repo view VoicenterTeam/gossipper-skills 2>&1 | head -3
```
Expected: `GraphQL: Could not resolve to a Repository with the name 'VoicenterTeam/gossipper-skills'.` (or similar 404 message). If the repo DOES exist, **STOP** and surface to user — we need to decide whether to use the existing repo or rename.

- [ ] **Step 4: Confirm pre-restructure repo state**

Run:
```bash
cd /root/gosipper-skills && ls -d gossipper-build gossipper-run gossipper-analyze docs README.md 2>&1
```
Expected: all five paths exist. Confirms we're working from the post-Spec-A state and the move targets are correct.

- [ ] **Step 5: Confirm repo is NOT yet a git repo**

Run:
```bash
cd /root/gosipper-skills && git rev-parse --is-inside-work-tree 2>&1
```
Expected: `fatal: not a git repository (or any of the parent directories): .git`. If it IS already a git repo, surface to user — Task 10 needs to know whether to skip `git init` or branch from existing state.

---

## Task 1: Cross-reference scan (pre-restructure)

**Files:**
- Read-only scan of all files under `/root/gosipper-skills/`

- [ ] **Step 1: Search for intra-repo path references to top-level skill dirs**

Run:
```bash
cd /root/gosipper-skills && grep -rn --include="*.md" "gossipper-build/\|gossipper-run/\|gossipper-analyze/" . 2>/dev/null | grep -v "docs/_audit-artifacts" | grep -v "docs/superpowers/" | head -40
```

Expected: matches are docs-only references (README, audit docs, to-do.md). For each match, decide:
- **Reference to `gossipper-X/SKILL.md`, `gossipper-X/examples/...`, `gossipper-X/references/...`**: these paths will move to `skills/gossipper-X/...` in Task 2. Note them; rewrite in Task 2 Step 4.
- **Reference to `gossipper-X` as a skill name (no slash)**: these are skill names, not paths. Leave alone.

- [ ] **Step 2: Save the scan output**

Run:
```bash
cd /root/gosipper-skills && grep -rn --include="*.md" "gossipper-build/\|gossipper-run/\|gossipper-analyze/" . 2>/dev/null | grep -v "docs/_audit-artifacts" | grep -v "docs/superpowers/" > /tmp/restructure-refs.txt
wc -l /tmp/restructure-refs.txt
```
Expected: a manageable number (likely 10-30 lines). Each line: `<file>:<line>:<match text>`. This is the working list for Task 2 Step 4.

- [ ] **Step 3: Confirm gossipper-build/examples + gossipper-run/SKILL.md etc. paths**

Run:
```bash
ls /root/gosipper-skills/gossipper-build/examples/ 2>/dev/null | head -5
ls /root/gosipper-skills/gossipper-run/ 2>/dev/null
ls /root/gosipper-skills/gossipper-analyze/examples/ 2>/dev/null
```
Expected: directories populated. Confirms restructure source state.

---

## Task 2: Restructure — move three skill dirs into `skills/`

**Files:**
- Move: `gossipper-build/` → `skills/gossipper-build/`
- Move: `gossipper-run/` → `skills/gossipper-run/`
- Move: `gossipper-analyze/` → `skills/gossipper-analyze/`
- Modify: any files identified in Task 1 Step 2 that reference the old paths

- [ ] **Step 1: Create the `skills/` parent directory**

Run:
```bash
mkdir -p /root/gosipper-skills/skills
ls -d /root/gosipper-skills/skills
```
Expected: directory exists.

- [ ] **Step 2: Move the three skill directories**

Run:
```bash
cd /root/gosipper-skills
mv gossipper-build skills/gossipper-build
mv gossipper-run skills/gossipper-run
mv gossipper-analyze skills/gossipper-analyze
ls skills/
```
Expected: `skills/` now contains `gossipper-build`, `gossipper-run`, `gossipper-analyze`. Top-level `gossipper-*` dirs gone.

- [ ] **Step 3: Verify SKILL.md files are reachable at new paths**

Run:
```bash
ls /root/gosipper-skills/skills/gossipper-build/SKILL.md /root/gosipper-skills/skills/gossipper-run/SKILL.md /root/gosipper-skills/skills/gossipper-analyze/SKILL.md
```
Expected: all three paths exist. If any missing, the `mv` failed — investigate.

- [ ] **Step 4: Update internal references**

For each entry in `/tmp/restructure-refs.txt` from Task 1:
- Open the file at the cited line.
- Determine whether the reference is to a path (needs rewriting) or a skill name (leave alone).
- For paths, prepend `skills/` — e.g., `gossipper-analyze/examples/call-record-...` → `skills/gossipper-analyze/examples/call-record-...`.

Use `Edit` for each rewrite. Do NOT use `sed` over the whole tree — that would catch skill-name mentions that should stay.

Common locations expected to need updates:
- `README.md` — repository layout section, "Loading the skills" section
- `docs/to-do.md` — "Skill loader / packaging" section may mention paths
- `docs/00-skills-responsibility.md`, `docs/PLAN.md`, `docs/KICKOFF-PROMPT.md` — possible path references

- [ ] **Step 5: Verify no stale path references remain**

Run:
```bash
grep -rn --include="*.md" "gossipper-build/\|gossipper-run/\|gossipper-analyze/" /root/gosipper-skills/ 2>/dev/null | grep -v "docs/_audit-artifacts" | grep -v "docs/superpowers/" | grep -v "skills/gossipper-"
```
Expected: empty output. If any matches remain, they're either intentional (e.g., a literal quote in a code block) or missed — review each.

The `grep -v "skills/gossipper-"` filter excludes correct post-restructure paths.

---

## Task 3: Create `.claude-plugin/plugin.json`

**Files:**
- Create: `.claude-plugin/plugin.json`

- [ ] **Step 1: Create the `.claude-plugin/` directory**

Run:
```bash
mkdir -p /root/gosipper-skills/.claude-plugin
```
Expected: directory exists.

- [ ] **Step 2: Write `plugin.json`**

Write to `/root/gosipper-skills/.claude-plugin/plugin.json`:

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
  "license": "AGPL-3.0-or-later",
  "keywords": ["sip", "voip", "load-testing", "gossipper", "sipcapture", "skills"],
  "gossipperVersion": "0.1.60-rtcpmuxpatch2"
}
```

- [ ] **Step 3: Verify JSON is valid**

Run:
```bash
jq . /root/gosipper-skills/.claude-plugin/plugin.json > /dev/null && echo "OK"
```
Expected: `OK`. If `jq` reports a parse error, the file has malformed JSON — fix.

- [ ] **Step 4: Confirm field values match spec**

Run:
```bash
jq -r '.name, .version, .license, .gossipperVersion' /root/gosipper-skills/.claude-plugin/plugin.json
```
Expected (four lines):
```
gossipper
0.1.0
AGPL-3.0-or-later
0.1.60-rtcpmuxpatch2
```

---

## Task 4: Create `.claude-plugin/marketplace.json`

**Files:**
- Create: `.claude-plugin/marketplace.json`

- [ ] **Step 1: Write `marketplace.json`**

Write to `/root/gosipper-skills/.claude-plugin/marketplace.json`:

```json
{
  "$schema": "https://anthropic.com/claude-code/marketplace.schema.json",
  "name": "voicenter",
  "description": "Voicenter DevOps Claude Code plugins for SIP / VoIP tooling.",
  "owner": {
    "name": "Voicenter",
    "url": "https://github.com/VoicenterTeam"
  },
  "plugins": [
    {
      "name": "gossipper",
      "description": "SIP load testing with SIPCAPTURE Gossipper — build scenarios, run gossipper, analyze outputs. Three skills, one workflow.",
      "author": {
        "name": "Voicenter"
      },
      "category": "testing",
      "source": "./",
      "homepage": "https://github.com/VoicenterTeam/gossipper-skills"
    }
  ]
}
```

- [ ] **Step 2: Verify JSON is valid**

Run:
```bash
jq . /root/gosipper-skills/.claude-plugin/marketplace.json > /dev/null && echo "OK"
```
Expected: `OK`.

- [ ] **Step 3: Confirm structure**

Run:
```bash
jq -r '.name, (.plugins | length), .plugins[0].name, .plugins[0].source' /root/gosipper-skills/.claude-plugin/marketplace.json
```
Expected:
```
voicenter
1
gossipper
./
```

---

## Task 5: Write `LICENSE` (AGPL-3.0)

**Files:**
- Create: `LICENSE`

- [ ] **Step 1: Fetch the AGPL-3.0 SPDX text**

Run:
```bash
gh api licenses/agpl-3.0 --jq '.body' > /root/gosipper-skills/LICENSE
wc -l /root/gosipper-skills/LICENSE
```
Expected: file written, line count ≥ 600 (full AGPL-3.0 text is long). If line count is suspiciously small, try alternative:
```bash
curl -fsSL https://www.gnu.org/licenses/agpl-3.0.txt > /root/gosipper-skills/LICENSE
```

- [ ] **Step 2: Prepend a brief copyright header**

Edit the very top of `LICENSE` to begin with:

```
Copyright (c) 2026 Voicenter Team
https://github.com/VoicenterTeam/gossipper-skills

This file is part of gossipper-skills.

gossipper-skills is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published
by the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

gossipper-skills is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.

---

```

The `---` separator then the full AGPL-3.0 text from Step 1 follows.

- [ ] **Step 3: Verify**

Run:
```bash
head -5 /root/gosipper-skills/LICENSE
grep -c "GNU AFFERO GENERAL PUBLIC LICENSE" /root/gosipper-skills/LICENSE
```
Expected: first lines show the Voicenter copyright header. Grep returns ≥ 1 (the AGPL body is present).

---

## Task 6: Write `CONTRIBUTING.md`

**Files:**
- Create: `CONTRIBUTING.md`

- [ ] **Step 1: Write the file**

Write to `/root/gosipper-skills/CONTRIBUTING.md`:

```markdown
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
```

- [ ] **Step 2: Verify**

Run:
```bash
wc -l /root/gosipper-skills/CONTRIBUTING.md
grep -c "Reporting issues\|Suggesting skill changes\|Version pinning policy" /root/gosipper-skills/CONTRIBUTING.md
```
Expected: line count ≥ 30. Grep returns `3`.

---

## Task 7: Write `CHANGELOG.md`

**Files:**
- Create: `CHANGELOG.md`

- [ ] **Step 1: Write the file**

Write to `/root/gosipper-skills/CHANGELOG.md`:

```markdown
# Changelog

All notable changes to this project will be documented in this file.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] — 2026-05-25

### Added

- Initial public release as a Claude Code plugin.
- Three skills bundled:
  - `gossipper-build` — author Gossipper XML scenarios (UAC, REGISTER+digest, 3PCC, port from SIPp, convert from PCAP).
  - `gossipper-run` — invoke gossipper (CLI / management server / hybrid composite) with transport, rate, HEP/OTLP, and health threshold flags wired.
  - `gossipper-analyze` — interpret summary JSON / trace CSVs / per-call records JSONL and produce structured findings with verdict + concerns + correlation pointers.
- Pinned to Gossipper 0.1.60-rtcpmuxpatch2 (Voicenter patch build).
  Original skill content authored against 0.1.41 (sipcapture/gossipper
  on `main`, audited 2026-05-18); re-validated against 0.1.60 and
  field-name / failure-classification drift corrected
  (see `docs/_audit-artifacts/` and `docs/to-do.md`).
- Audit artifacts (`gossipper -h` / `sipp -h` / `server -h` outputs)
  committed under `docs/_audit-artifacts/` for traceability.
- Real call-record fixtures (`gossipper_call_record_v1`) and a clean-
  pass summary JSON committed under
  `skills/gossipper-analyze/examples/`.

### License

- Adopts AGPL-3.0-or-later to match upstream `sipcapture/gossipper`.
```

- [ ] **Step 2: Verify**

Run:
```bash
grep -c "## \[0.1.0\]" /root/gosipper-skills/CHANGELOG.md
grep -c "AGPL-3.0\|0.1.60-rtcpmuxpatch2" /root/gosipper-skills/CHANGELOG.md
```
Expected: first grep returns `1`, second returns ≥ `2`.

---

## Task 8: Write `.gitignore`

**Files:**
- Create: `.gitignore`

- [ ] **Step 1: Write the file**

Write to `/root/gosipper-skills/.gitignore`:

```
# Editor / IDE
*.swp
*.swo
.idea/
.vscode/
*.iml

# OS noise
.DS_Store
Thumbs.db
desktop.ini

# Local capture artifacts (committed fixtures live under skills/gossipper-analyze/examples/)
/*.jsonl
/*.json
/tmp/
*.pid

# Python tooling (if anyone adds scripts later)
__pycache__/
*.pyc
.venv/

# Node tooling (similarly)
node_modules/
```

- [ ] **Step 2: Verify**

Run:
```bash
wc -l /root/gosipper-skills/.gitignore
grep -c "/\*\.jsonl" /root/gosipper-skills/.gitignore
```
Expected: line count ≥ 15. Second grep returns `1` (root-level jsonl files ignored — fixtures under `skills/` survive).

---

## Task 9: Rewrite `README.md`

**Files:**
- Modify: `README.md` (full rewrite)

- [ ] **Step 1: Back up current README**

Run:
```bash
cp /root/gosipper-skills/README.md /tmp/old-readme-backup.md
```
Expected: backup saved. Useful for reference during rewrite.

- [ ] **Step 2: Read the current README**

Read `/root/gosipper-skills/README.md` end-to-end. Note any content the rewrite should preserve verbatim (the boundaries table, the workflow direction sentence, etc.).

- [ ] **Step 3: Write the new README**

Replace `/root/gosipper-skills/README.md` entirely with:

````markdown
# gossipper-skills

Three Claude Code skills for working with the SIPCAPTURE Gossipper SIP
load generator: **build** scenarios, **run** gossipper, **analyze**
outputs. Built by Voicenter DevOps.

Pinned to **Gossipper 0.1.60-rtcpmuxpatch2** (Voicenter patch build;
original audit 2026-05-18 against 0.1.41, re-validated 2026-05-25).

## Install

```
/plugin marketplace add VoicenterTeam/gossipper-skills
/plugin install gossipper@voicenter
```

That's it. Three skills become available in your Claude Code session.

## What you get

| Skill | Use when |
|---|---|
| **gossipper-build** | Author a SIP scenario (XML) — vanilla UAC, REGISTER with digest auth, 3PCC master, port from SIPp, convert from PCAP. |
| **gossipper-run** | Invoke gossipper — pick transport / rate / output flags, wire HEP + OTLP, manage long-running jobs via the management server, generate Cowork-shaped run profiles. |
| **gossipper-analyze** | Interpret gossipper output — classify failures from per-call `error` strings, convert RTCP jitter to ms by codec, propose `-health_*` thresholds, surface Call-IDs and time windows for HOMER/qryn correlation. |

Workflow direction: build → run → analyze. Each skill is also
independently usable.

## Requirements

- Claude Code (any version supporting `/plugin marketplace` + `/plugin install`).
- Gossipper 0.1.60-rtcpmuxpatch2 on the target host (or compatible). The
  skills are content-pinned to this version; older / newer binaries
  may surface drift (see `docs/to-do.md`).
- For `gossipper-analyze`: read access to the filesystem holding
  `calls.jsonl`, `summary.json`, and trace CSVs from the gossipper
  run.

## Quick start

**Author a scenario** (`gossipper-build`):

> "Write me a UAC scenario that calls a UAS at 10.0.0.5:5060, expects 200 OK, sends BYE."

**Run it** (`gossipper-run`):

> "Generate an invocation for the scenario above, against 10.0.0.5:5060 at 50 cps for 60 seconds, with HEP to homer.internal:9060 and summary JSON output."

**Analyze the result** (`gossipper-analyze`):

> "Here's the summary JSON and calls.jsonl from that run [attached]. Give me a findings report."

## Repository layout

```
gossipper-skills/
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── skills/
│   ├── gossipper-build/        # SKILL.md + examples/ + references/
│   ├── gossipper-run/          # SKILL.md + references/
│   └── gossipper-analyze/      # SKILL.md + examples/ + references/
├── docs/                       # planning + audit artifacts (internal)
├── LICENSE                     # AGPL-3.0 (matches upstream)
├── CHANGELOG.md
├── CONTRIBUTING.md
└── README.md
```

Each skill has a sharp boundary; no skill calls another. Coordination
happens at the agent / conversation level. See
`docs/00-skills-responsibility.md` for the full boundary spec.

## Known gaps and roadmap

See `docs/to-do.md`. Current v0.1.0 ships with:

- Full validation pending (planned for v0.2 per the validation harness
  spec in `docs/superpowers/specs/`).
- Cowork loader and MCP TypeScript SDK loader paths untested.

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## License

AGPL-3.0-or-later. See [`LICENSE`](./LICENSE).
````

- [ ] **Step 4: Verify**

Run:
```bash
grep -c "^## " /root/gosipper-skills/README.md
grep -c "/plugin marketplace add VoicenterTeam/gossipper-skills" /root/gosipper-skills/README.md
grep -c "AGPL-3.0" /root/gosipper-skills/README.md
```
Expected: first grep returns ≥ `6` (sections: Install / What you get / Requirements / Quick start / Repository layout / Known gaps / Contributing / License). Second returns `1`. Third returns ≥ `1`.

---

## Task 10: Initialize git and create focused commits

**Files:** none (git operations only)

- [ ] **Step 1: Initialize the repo**

Run:
```bash
cd /root/gosipper-skills
git init -b main
git config user.name "Voicenter DevOps"
git config user.email "devops@voicenter.com"
```

Expected: `Initialized empty Git repository in /root/gosipper-skills/.git/`. Local-only git config (no `--global`) so this doesn't touch any other repo on the box.

- [ ] **Step 2: First commit — pre-Spec-A baseline**

Add and commit the pre-Spec-A state of the repo, MINUS Spec A's changes. This is hard to reconstruct exactly without prior git history, so we take a simpler approach: do a single "initial import" commit of the current state (post-Spec-A, pre-restructure-files-added).

Wait — at this point in the plan, restructure (Task 2) and Spec-B file additions (Tasks 3–9) have already happened. The working tree contains everything. We can either:

a) **Recommended:** Squash to a single initial commit (`Initial public release v0.1.0`). Loses Spec A/B step history but is honest about what's shipping.

b) Reconstruct a fake commit sequence after the fact — error-prone and not helpful.

Proceed with (a). Run:

```bash
cd /root/gosipper-skills
git add -A
git status --short | wc -l
```
Expected: ≥ 30 files staged (the full repo content). If `wc -l` returns a suspiciously low number (< 20), something didn't stage — investigate.

- [ ] **Step 3: Inspect staged content for accidental inclusions**

Run:
```bash
cd /root/gosipper-skills
git status --short | grep -E "\.env|credentials|secret|token|\.pem|id_rsa" 2>&1
```
Expected: no matches. If anything looks sensitive, **STOP** and review before committing.

Also confirm `/tmp` and capture-junk aren't staged:
```bash
git status --short | head -20
git ls-files | grep -E "^tmp/|^/tmp" 2>&1
```
Expected: no `/tmp` paths in tracked files.

- [ ] **Step 4: Initial commit**

Run:
```bash
cd /root/gosipper-skills
git commit -m "$(cat <<'EOF'
Initial public release v0.1.0

Three Claude Code skills for the SIPCAPTURE Gossipper SIP load generator:
gossipper-build, gossipper-run, gossipper-analyze.

Pinned to Gossipper 0.1.60-rtcpmuxpatch2 (Voicenter patch build).
Original content audited 2026-05-18 against 0.1.41, re-validated and
field-name / failure-classification drift corrected 2026-05-25.
EOF
)"
```

Expected: commit created. `git log --oneline` should now show one commit.

- [ ] **Step 5: Tag v0.1.0**

Run:
```bash
cd /root/gosipper-skills
git tag -a v0.1.0 -m "v0.1.0 — Initial public release"
git tag --list
```
Expected: `v0.1.0` tag listed.

---

## Task 11: Create the GitHub repo

**Files:** none (gh operations only)

- [ ] **Step 1: Create the repo via gh**

Run:
```bash
gh repo create VoicenterTeam/gossipper-skills \
  --public \
  --description "Three Claude Code skills for SIPCAPTURE Gossipper SIP load testing: build scenarios, run gossipper, analyze outputs." \
  --homepage "https://github.com/VoicenterTeam/gossipper-skills"
```

Expected: prints something like `✓ Created repository VoicenterTeam/gossipper-skills on GitHub`. If it fails with a permissions error, **STOP** — check Task 0 Step 2's admin role result.

- [ ] **Step 2: Add the remote**

Run:
```bash
cd /root/gosipper-skills
git remote add origin git@github.com:VoicenterTeam/gossipper-skills.git
git remote -v
```

Expected: `origin` listed with the SSH URL. If SSH isn't set up, fall back to HTTPS:
```bash
git remote set-url origin https://github.com/VoicenterTeam/gossipper-skills.git
```

The token already has `repo` scope, so HTTPS push will work via gh's credential helper.

- [ ] **Step 3: Verify gh credential helper is set up**

Run:
```bash
gh auth setup-git
```
Expected: no output or a brief confirmation. Subsequent `git push` via HTTPS will use the gh token automatically.

---

## Task 12: Push + configure GitHub repo settings

**Files:** none (gh operations only)

- [ ] **Step 1: Push main branch**

Run:
```bash
cd /root/gosipper-skills
git push -u origin main
```
Expected: push succeeds; main branch published. If it fails on auth, re-run `gh auth setup-git` (Task 11 Step 3) or verify SSH key setup.

- [ ] **Step 2: Push tags**

Run:
```bash
cd /root/gosipper-skills
git push --tags
```
Expected: `v0.1.0` tag pushed.

- [ ] **Step 3: Configure repo settings**

Run:
```bash
gh repo edit VoicenterTeam/gossipper-skills \
  --enable-issues=true \
  --enable-wiki=false \
  --enable-discussions=false \
  --add-topic=sip \
  --add-topic=voip \
  --add-topic=load-testing \
  --add-topic=gossipper \
  --add-topic=sipcapture \
  --add-topic=claude-code \
  --add-topic=claude-skills
```
Expected: settings applied. Issues enabled (CONTRIBUTING.md points users there), Wiki disabled (docs live in-repo), Discussions disabled (can enable later if community gets active).

- [ ] **Step 4: Create the v0.1.0 GitHub release**

Run:
```bash
gh release create v0.1.0 \
  --repo VoicenterTeam/gossipper-skills \
  --title "v0.1.0 — Initial public release" \
  --notes "$(cat /root/gosipper-skills/CHANGELOG.md | sed -n '/## \[0.1.0\]/,/## \[/p' | sed '$d')"
```
Expected: GitHub release created from the tag, with CHANGELOG's `[0.1.0]` section as the notes body. Visible at `https://github.com/VoicenterTeam/gossipper-skills/releases`.

- [ ] **Step 5: Confirm public-facing state**

Run:
```bash
gh repo view VoicenterTeam/gossipper-skills | head -10
gh release view v0.1.0 --repo VoicenterTeam/gossipper-skills | head -5
```
Expected: repo description matches; release exists.

---

## Task 13: Smoke test the install path

**Files:** none (install test only)

This task is partially dependent on Claude Code session control — the
actual `/plugin install` needs to be run in a Claude Code session.
Steps below cover what an executing agent can verify; the final
end-to-end smoke is a manual user step.

- [ ] **Step 1: Verify marketplace.json is reachable from raw GitHub**

Run:
```bash
curl -fsSL https://raw.githubusercontent.com/VoicenterTeam/gossipper-skills/main/.claude-plugin/marketplace.json | jq .
```
Expected: the marketplace.json prints. Confirms the file is in main branch and reachable to the marketplace add resolver.

- [ ] **Step 2: Verify plugin.json is reachable**

Run:
```bash
curl -fsSL https://raw.githubusercontent.com/VoicenterTeam/gossipper-skills/main/.claude-plugin/plugin.json | jq .
```
Expected: plugin.json prints.

- [ ] **Step 3: Verify skill directory structure on remote**

Run:
```bash
gh api repos/VoicenterTeam/gossipper-skills/contents/skills --jq '.[].name'
```
Expected:
```
gossipper-analyze
gossipper-build
gossipper-run
```

- [ ] **Step 4: Hand off to user for in-Claude-Code smoke test**

Surface to user with this exact text:

> "Repo published. To smoke-test install:
> 1. Open a fresh Claude Code session.
> 2. `/plugin marketplace add VoicenterTeam/gossipper-skills`
> 3. `/plugin install gossipper@voicenter`
> 4. Confirm `/plugin` lists `gossipper` as installed.
> 5. Confirm all three skills (`gossipper-build`, `gossipper-run`, `gossipper-analyze`) appear in the available-skills list.
> 6. Invoke each skill with a simple prompt and confirm it loads without path-resolution errors.
>
> Report back: pass / fail per step, and any error messages."

Wait for user confirmation before declaring Task 13 complete. If user reports failures, return to the relevant earlier task to fix the manifests or layout.

---

## Task 14: Final verification — Spec B done-when

**Files:** none (verification only)

- [ ] **Step 1: No broken intra-repo path refs**

Run:
```bash
grep -rn --include="*.md" "^\(gossipper-build/\|gossipper-run/\|gossipper-analyze/\)" /root/gosipper-skills/ 2>/dev/null | grep -v "docs/_audit-artifacts" | grep -v "docs/superpowers/"
```
Expected: empty (or only intentional historical references in audit docs). All other "gossipper-X/" references should now be "skills/gossipper-X/" or skill names without slash.

- [ ] **Step 2: All required v1.0 files present**

Run:
```bash
for f in LICENSE README.md CONTRIBUTING.md CHANGELOG.md .gitignore .claude-plugin/plugin.json .claude-plugin/marketplace.json; do
  if [ -f "/root/gosipper-skills/$f" ]; then
    echo "OK: $f ($(wc -l < "/root/gosipper-skills/$f") lines)"
  else
    echo "MISSING: $f"
  fi
done
```
Expected: all seven files marked `OK`.

- [ ] **Step 3: All three skills under skills/**

Run:
```bash
for s in gossipper-build gossipper-run gossipper-analyze; do
  if [ -f "/root/gosipper-skills/skills/$s/SKILL.md" ]; then
    echo "OK: skills/$s/SKILL.md"
  else
    echo "MISSING: skills/$s/SKILL.md"
  fi
done
```
Expected: all three marked `OK`.

- [ ] **Step 4: Tag v0.1.0 pushed**

Run:
```bash
gh api repos/VoicenterTeam/gossipper-skills/git/refs/tags/v0.1.0 --jq '.ref'
```
Expected: `refs/tags/v0.1.0`.

- [ ] **Step 5: Smoke test confirmed by user**

Confirm Task 13 Step 4 received a user response with all install steps passing. If not, do NOT mark Spec B complete.

- [ ] **Step 6: All passed → Spec B is done**

When Steps 1–5 are all green, Spec B is complete and v0.1.0 is publicly released. Surface to user:

> "Spec B complete. v0.1.0 published at https://github.com/VoicenterTeam/gossipper-skills. Ready to proceed to Spec C (validation harness)."

---

## Out-of-band scenarios

These aren't part of the happy path but should be handled if they come up.

### If the upstream license isn't actually AGPL-3.0

Plan assumes AGPL-3.0 based on pre-research. If during Task 5 the licence body looks different, surface to user before writing LICENSE.

### If `gh repo create` fails on naming conflict

Re-check Task 0 Step 3. If the repo was created between pre-flight and Task 11 by another actor, pause and surface.

### If push fails on credential issue

Re-run `gh auth setup-git`. If still failing, fall back to:
```bash
gh repo clone VoicenterTeam/gossipper-skills /tmp/test-clone
```
to verify gh credentials work for repo operations.

### If user reports install failure at Task 13 Step 4

Common causes:
- `marketplace.json` schema mismatch — verify against the example at `/root/.claude/plugins/marketplaces/claude-plugins-official/.claude-plugin/marketplace.json` and adjust.
- Skill files not auto-discovered — confirm `skills/*/SKILL.md` paths and frontmatter format match other working plugins (e.g., obra/superpowers).
- Cache / index issue — user can try `/plugin marketplace update voicenter` before re-installing.

Iterate the relevant manifest/file; do NOT re-tag v0.1.0 — if structural fix is needed, push the fix, ask the user to `/plugin marketplace update voicenter` and retry install.
