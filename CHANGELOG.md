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
