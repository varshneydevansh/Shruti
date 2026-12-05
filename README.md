# Shruti

> **2026-12-05 Status:** `aKriti` (vision/documents) + `lipi-core` are being built first; `Shruti` follows right after using the same `lipi-core` foundation. Open-weights amendment is adopted (Apache-2.0 / MIT / BSD / OpenMDW-1.1). Full active blueprint: [docs/BLUEPRINT_2026_11.md](docs/BLUEPRINT_2026_11.md).

`Shruti` is a local-first Indic speech model family, runtime, and learning project covering **STT (dictation)**, **natural Indic TTS**, and **full-duplex voice chat (STS)**—designed both as a standalone voice engine and as the live voice layer paired with `aKriti`.

## Capability Lanes

1. **Lane 2A — Indic Dictation & Per-Word Script Rendering:** Streaming Hindi/Hinglish/regional ASR with `lipi-core` script rendering, dual-script vocabulary biasing, and explicit uncertainty states (`tentative` / `settling` / `committed`).
2. **Lane 2B — Natural Full-Duplex Voice Mode (STS):** Real-time 24 kHz bidirectional conversation with barge-in, backchannels, and turn-taking—combining a **Dual-Brain foreground/background architecture** (fast foreground voice/turn-taking model + `aKriti` background vision/reasoning brain), `Haru`-style 7.5 Hz MeanFlow full-duplex speech, `Kuroko`-style lightweight streaming turn-taking, and `Alpa` / `Spero-1` physical-acoustics TTS techniques.

## Model Family Tiers

| Tier | Purpose | Initial scale | Primary runtime |
|---|---|---:|---|
| `Zero` | Learn and implement the full ASR path from scratch | 5M–20M | local Mac / Colab |
| `Tiny` | Streaming local dictation, turn-taking, and tiny TTS | 5M–50M | laptop CPU/GPU, browser/mobile |
| `Small` | High-quality multilingual / Hinglish transcription & TTS | 80M–250M | desktop GPU, Apple Silicon |
| `Core` | Full-duplex voice & domain-adapted workstation engine | 300M–4B+ | workstation / server |

## Repository Layout

```text
Shruti/
├── Zero/       first recognizer from scratch
├── Tiny/       streaming and device-efficient recognizer
├── Small/      multilingual and code-mixed local recognizer
├── Core/       high-quality workstation & full-duplex tier
└── docs/       active architecture, blueprint, evaluation, and archive/
```

Each tier folder contains `README.md` (role), `PLAN.md` (chronological learning phases), and `SPEC.md` (contracts and promotion gates).

## Active Documentation

- [docs/BLUEPRINT_2026_11.md](docs/BLUEPRINT_2026_11.md) — Current architecture blueprint (including §9 full-duplex & dual-brain design)
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — Pipeline architecture and interfaces
- [docs/EVALUATION.md](docs/EVALUATION.md) — Script-neutral metrics (`OIWER`, `SN-WER`, `MUCS`, `Vaani`, `IndicVoices`)
- [docs/TRANSCRIPT_SPEC.md](docs/TRANSCRIPT_SPEC.md) — `ShrutiTranscript` data contract
- [docs/FULL_DUPLEX_ARCHITECTURE_AND_PLAN.md](docs/FULL_DUPLEX_ARCHITECTURE_AND_PLAN.md) — Full-duplex session design
- [docs/OWNERSHIP_AND_LICENSING.md](docs/OWNERSHIP_AND_LICENSING.md) — Licensing & lineage policy
- [docs/BRAND_AND_FRIENDS.md](docs/BRAND_AND_FRIENDS.md) — Naming and characters
- Historical research drafts live in `docs/archive/`.

## License

Project code and documentation are licensed under Apache License 2.0 ([LICENSE](LICENSE)). Model weights and datasets keep their own verified licences; see [docs/OWNERSHIP_AND_LICENSING.md](docs/OWNERSHIP_AND_LICENSING.md).
