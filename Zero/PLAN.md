# Shruti Zero Chronological Plan

## Phase 0: contracts and environment

- Define audio and transcript fixtures.
- Implement configuration and deterministic seeds.
- Produce one dataset manifest.
- Declare local or optional Colab compute, actual environment, cloud-data permissions and per-run/cumulative budgets using [the resumable workflow](../docs/COLAB_RESUMABLE_EXPERIMENT_WORKFLOW.md). No accelerator or session duration is guaranteed.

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

Planned SHR-COLAB-RESUME-01 is a tiny-loop learning exercise: checkpoint only at complete optimizer boundaries, retain model/optimizer/scheduler/scaler/RNG/data progress, and recover from an incomplete published generation by falling back explicitly. Weights-only loading is not a full resume; cross-hardware continuation is a recorded child run. Do not claim bitwise reproducibility from seeds alone.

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
- speaker/session/source-grouped splits, independent calibration data, real read/spontaneous/noise cases and exact names/numbers; keep tiny-set overfit and unseen-audio evidence separate.

Gate: reproducible report on unseen fixtures.

Optional follow-up: [owned CTC forced alignment](../docs/CTC_FORCED_ALIGNMENT_PLAN.md), starting with constructed paths, then independently supplied text over bounded eligible recordings after the unseen-audio gate. Learn blanks/repeats, maximum-path search, source-sample mapping and mismatch handling. Timing proposals do not verify spoken words or create training transcripts. This is not a new Zero completion gate and must not block Tiny's fixed streaming baseline. [Voxtral-inspired research](../docs/VOXTRAL_3_STREAMING_RESEARCH.md) and TTS remain later controlled experiments.

## Phase 5: systems laboratory

This can be an offline learning experiment. Tiny's streaming baseline is still required before making live-dictation latency, cache or commit claims. Colab may train the model; profile the intended local target for deployment conclusions. Diffusion, adaptive depth and lower-bit kernels do not replace the first evaluated control.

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
