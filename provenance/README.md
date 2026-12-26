# SeekingSota Studio Cryptographic Provenance Ledger (2026)

> Systems of causality. Artifacts of human choice.

This directory anchors the SHA-256 manifest and Bitcoin-backed OpenTimestamps (`.ots`) proof for the 2026 SeekingSota Studio exhibition canon and the four-language exhibition monograph *Cognitive Diet: An Exhibition Companion and Guided Walkthrough* (`SSP-2026-M01-EN`, `SSP-2026-M01-DE`, `SSP-2026-M01-ES`, `SSP-2026-M01-ZH`).

## Canonical Verification Endpoints

- Public manifest: https://seekingsota.com/.well-known/provenance-manifest-2026.json
- OpenTimestamps proof: https://seekingsota.com/.well-known/provenance-manifest-2026.json.ots
- Exhibition monograph press page: https://seekingsota.com/press/#cognitive-diet-monograph

## Independent Verification

1. Verify `provenance-manifest-2026.json.ots` against `provenance-manifest-2026.json` via https://opentimestamps.org or `ots verify provenance-manifest-2026.json.ots`.
2. Recompute `sha256sum` on any public exhibition artwork or monograph PDF/EPUB and match it against the corresponding entry in `provenance-manifest-2026.json`.
