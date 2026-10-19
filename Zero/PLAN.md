# Shruti Zero Chronological Plan

## Phase 0: contracts and environment

- Define audio and transcript fixtures.
- Implement configuration and deterministic seeds.
- Produce one dataset manifest.

Gate: one fixture can be loaded repeatedly with identical samples and transcript.

## Phase 1: understand audio

- Plot waveform.
- Generate tones and demonstrate sampling/aliasing.
- Implement direct DFT for a tiny input.
- Implement/understand radix-2 FFT.
- Build STFT and log-Mel features.

Gate: owned features agree with a trusted reference within tolerance.

## Phase 2: PyTorch fundamentals

- tensors, shapes, modules, autograd;
- optimizer and training loop;
- gradient accumulation and clipping;
- checkpoint save/resume.

Gate: a tiny synthetic sequence task overfits predictably.

## Phase 3: first ASR baseline

- convolutional subsampling;
- BiGRU or very small Conformer encoder;
- linear CTC head;
- greedy decoder.

Gate: overfit a deliberately tiny speech subset and explain why it succeeds.

## Phase 4: real evaluation

- fixed train/dev/test split;
- CER/WER;
- error buckets for deletion/insertion/substitution;
- Unicode/native-script checks.

Gate: reproducible report on unseen fixtures.

## Phase 5: systems laboratory

- Follow [ASR-MEM-01](../docs/ASR_MEMORY_EXPERIMENT_PLAN.md) once Phase 4 has reproducible unseen-audio results; an overfit demonstration alone cannot establish the accuracy gate.
- profile data loading, frontend, forward, backward, optimizer;
- compare FP32 and FP16;
- identify one measured bottleneck;
- implement one justified improvement.

Gate: before/after report with accuracy unchanged within tolerance.

## Phase 6: local inference

- audio-file CLI;
- checkpoint/model card;
- ShrutiTranscript output.

Gate: one command produces text, timings, confidence placeholder, and provenance.
