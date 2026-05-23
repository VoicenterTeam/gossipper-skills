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
