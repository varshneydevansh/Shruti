# Shruti Multimodal Open-Weight Research Plan

## Purpose

Evaluate whether ideas or approved open weights from general audio/image/text models can improve Shruti without turning Shruti into a general multimodal chat model.

Shruti's source of truth remains acoustic evidence and `ShrutiTranscript`.

## Classification

| Candidate class | Classification | Shruti role |
|---|---|---|
| compact edge multimodal weights | `short-audio comparison only` | Measure multilingual transcription and local footprint; no automatic promotion. |
| medium unified multimodal decoder | `architecture reference / Core comparison` | Test lightweight audio projection and shared-decoder adaptation under a fixed budget. |
| sparse model with modest active parameters but very large total weights | `reject for Tiny/Small; usually reject for Core` | Active compute does not remove storage, loading, memory-bandwidth, and deployment costs. |
| very-large generalist model | `reject as Shruti base` | May motivate calibration or tool-use hypotheses but violates local-first goals. |

## Hypotheses

Named research records:

- [Parakeet Redux compression](PARAKEET_REDUX_COMPRESSION_RESEARCH.md): dedicated ASR compression and CPU execution reference, including material noise regressions and absent Indic coverage.
- [Phonon-2 and MAI streaming](PHONON_2_AND_MAI_STREAMING_RESEARCH.md): low-bit ASR storage versus expanded runtime memory, English-only compression evidence, and precisely defined endpoint latency. Start with the owned [ASR-MEM-01](ASR_MEMORY_EXPERIMENT_PLAN.md) baseline and INT8 experiment.
- [AliceAI Foundation](ALICEAI_FOUNDATION_RESEARCH.md): text-only hybrid MoE reference for future Kriti architecture experiments; no direct Shruti acoustic or aKriti visual capability, and unsuitable for current local deployment.

### H1: lightweight audio projection

Project framed waveform or spectral features into a shared decoder space with fewer dedicated encoder layers.

Gate: lower latency or memory with no regression in CER/WER, timestamps, noise robustness, native scripts, or confidence calibration.

### H2: per-layer embedding capacity

Increase compact-model representational capacity through layer-specific lookup parameters rather than deeper runtime computation.

Gate: quality improves under an honest package-size and memory-bandwidth budget. Effective parameter marketing must not hide total stored parameters.

### H3: hybrid attention

Use bounded local attention for most streaming layers and occasional global/context layers for long-range language consistency.

Gate: cache remains bounded and committed transcript stability improves on long recordings.

### H4: sparse experts

Route frames/tokens through a subset of experts.

Gate: only after a dense baseline shows a measured capacity bottleneck. Include total weight storage, expert loading, memory bandwidth, routing stability, and device support in the cost.

### H5: calibrated abstention

Train and evaluate the recognizer to emit uncertainty, alternatives, or review requirements instead of fluent guesses.

Gate: lower false-certainty rate without making useful transcription excessively abstaining.

## Experiment order

1. Complete Shruti Zero and its CER/WER harness.
2. Establish streaming Tiny with bounded cache and partial/committed events.
3. Freeze multilingual, noisy, code-switched, names/numbers, and long-session fixtures.
4. Run compact architecture ablations without external weights.
5. If a failure remains, approve one license-compatible open-weight comparison through a manifest.
6. Compare short audio first, then streaming and long sessions.
7. Promote nothing that lacks timestamps, confidence, native-script fidelity, and sustained local runtime evidence.

## Required metrics

- CER, WER, and per-language CER/WER;
- code-switch and named-entity fidelity;
- timestamp error;
- confidence calibration and false-certainty rate;
- partial transcript churn and commit latency;
- real-time factor, peak RAM/VRAM, package size, startup time, and sustained thermal behavior;
- maximum stable session length;
- quality delta under FP32/FP16/INT8 or other declared precision.

## Rejection rules

- provider benchmark scores are not Shruti evidence;
- a 30-second transcription demo is not streaming ASR;
- active parameter count is not total deployment cost;
- broad multilingual claims do not establish Indic/code-mixed support;
- audio understanding does not establish verbatim transcription;
- a general multimodal model does not become Shruti's teacher, labeler, verifier, or product runtime.

## Relationship to Bolio and LibreOffice

Bolio and LibreOffice consume committed `ShrutiTranscript` events. They must remain indifferent to which approved Shruti tier produced them.

Any later note generation, command interpretation, translation, or document action is a derived service operating after transcription. It cannot overwrite the verbatim transcript or bypass preview and user approval.
