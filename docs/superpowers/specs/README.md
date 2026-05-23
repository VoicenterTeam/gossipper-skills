# v1.0 Release-Readiness Program

The `gossipper-skills` v1.0 ship is structured as three sequential
specs, each with its own design doc, implementation plan, and exit
criteria. This README is the navigation entry point.

**Last updated:** 2026-05-23
**Owner:** Voicenter DevOps (shlomi@starkey.co.il)

## The three specs

| Order | Spec | Design doc | What it produces |
|---|---|---|---|
| 1 | **A — Content gap closure** | [`2026-05-23-content-gap-closure-design.md`](./2026-05-23-content-gap-closure-design.md) | All `[partial]` / `TBD` markers resolved; `gossipper_call_record_v1` schema enumerated; PCMU default + `concerns[]` encoded in `gossipper-analyze` |
| 2 | **B — Plugin packaging + GitHub install** | [`2026-05-23-plugin-packaging-design.md`](./2026-05-23-plugin-packaging-design.md) | Repo restructured to Claude Code plugin layout; `.claude-plugin/` manifests; `LICENSE`/`CONTRIBUTING`/`CHANGELOG`; pushed to `github.com/VoicenterTeam/gossipper-skills`; smoke-installed via `/plugin install` |
| 3 | **C — Validation harness + gap-fix loop** | [`2026-05-23-validation-harness-design.md`](./2026-05-23-validation-harness-design.md) | 10 mandatory test cases executed against live Gossipper; transcripts committed under `docs/_validation-runs/`; iteration cap enforced; `to-do.md` reconciled |

## Dependency sequence

```
Spec A  ──completes──▶  Spec B  ──completes──▶  Spec C  ──completes──▶  Phase 5 (release)
   │                       │                       │
   │                       │                       └─ depends on Spec A's
   │                       │                          cli-help.txt, server-help.txt,
   │                       │                          and schema field table
   │                       │                          (used by hard checks)
   │                       │
   │                       └─ depends on Spec A's content being final
   │                          before file layout cements
   │
   └─ closes content gaps before they get baked into restructured
      file paths
```

Each spec's "Depends on" header restates this.

## Phase 5 — Public release checklist

After Spec C's exit criteria are all green, the v1.0 announce work is
short. Not a spec — just a checklist.

### Gate before announce

- [ ] Spec A done-when criteria all hold
- [ ] Spec B done-when criteria all hold (plugin install verified
      from fresh session)
- [ ] Spec C done-when criteria all hold (10 mandatory tests pass or
      documented as accepted limitations)
- [ ] `docs/to-do.md` reflects current post-validation state

### Release mechanics

- [ ] Bump `plugin.json` version if needed (default stays `0.1.0` for
      initial public release per Spec B)
- [ ] `CHANGELOG.md` `[0.1.0]` entry final, with validation date
- [ ] Tag `git tag -a v0.1.0 -m "Initial public release"`,
      `git push --tags`
- [ ] GitHub repo settings final: Issues enabled, Wiki disabled,
      Discussions optional, description set, topics tagged
      (`sip`, `voip`, `gossipper`, `sipcapture`, `claude-code`,
      `claude-skills`)
- [ ] Verify install from a brand-new machine / fresh Claude Code
      session that has not been used for testing

### Announce (decisions deferred to release-day)

- [ ] Where to announce? Candidates:
  - Voicenter internal channels (Slack, etc.)
  - SIPCAPTURE community channels (mailing list, Discord/Slack)
  - LinkedIn / Twitter / personal blog
  - Anthropic skills registry (if such exists at release time)
- [ ] Who writes the announce post (and in which voice — personal vs
      Voicenter brand)
- [ ] Whether to coordinate with SIPCAPTURE maintainers for a
      cross-reference in upstream `gossipper` README

### Post-release housekeeping

- [ ] Watch GitHub Issues tab for first-week reports
- [ ] Set up an upstream Gossipper version watch (release notification
      via GitHub) — version maintenance policy in `CONTRIBUTING.md`
- [ ] Open a `v0.2` milestone in GitHub Issues for any accepted
      limitations carried from Spec C
- [ ] Schedule a 30-day check-in: review issues, decide on a v0.2
      cycle

## Not in v1.0 (recorded for future cycles)

These are explicitly excluded by Spec B/C scope and stay in
`docs/to-do.md` as "Out of scope":

- Cowork loader path — needs separate validation cycle
- MCP TypeScript SDK loader path — same
- Autonomous observability (build → run → analyze on a schedule with
  escalation)
- Downstream HOMER/qryn query layer
- Three-plugin marketplace split (build / run / analyze as separable
  installs) — possible v0.x if the bundled shape proves wrong in
  practice

## When something changes

If a spec needs material revision after writing (test case added, scope
moved between specs, etc.), update the relevant design doc in place
and bump its `Status:` header. This README's "Last updated" date moves
to reflect any cross-spec edit.
