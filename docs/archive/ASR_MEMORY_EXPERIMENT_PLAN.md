# ASR-MEM-01: Owned Runtime Memory Experiment

Recorded: 2026-10-01.

Status: planned, not run. A runnable Zero baseline was not established by the inspected planning files. No baseline checkpoint, backend, calibration set, performance result, or winning configuration is selected here.

## 1. Research question

Can we reduce the owned recognizer's measured peak runtime memory while preserving held-out recognition accuracy and useful response time on one declared local device?

First hypothesis: an INT8 weight representation reduces peak process memory relative to the same model in the same CPU runtime at floating-point precision. If runtime overhead or activations dominate, park this hypothesis and open a separate buffer-lifetime experiment.

Starting target: at least 20% lower peak process memory for the same audio workload, with predeclared accuracy and latency tolerances. This is a proposed acceptance threshold, not a prediction.

## 2. Prerequisites

- Zero Phases 0-4 produce owned preprocessing, a trained checkpoint, a decoder, and unseen-audio CER/WER results.
- A deliberately overfit clip is a learning exercise, not the unseen-audio baseline.
- Freeze model and dataset manifests, language coverage, normalization, and inference settings.
- Choose a runtime supporting both the floating-point and INT8 variants of the selected architecture. If it does not support the model, record the limitation; do not change architecture to disguise the mismatch.
- When export is necessary, compare source inference against the exported floating-point model before comparing exported floating point against exported INT8.
- Checkpoint selection, calibration, and optimization use train/dev material. Hold out the promotion set from tuning.
- Declare CPU thread count, hardware, operating system, precision, and power mode.

Hindi, English, and Hinglish are intended evaluation lanes. Unsupported languages are marked unsupported. If Zero initially supports only one language, its optimization result applies only to that language; Tiny's multilingual promotion waits for the other slices.

## 3. Chronological experiment

### M0: own the audio and recognizer

Complete waveform, DFT/FFT, STFT, log-Mel features, tensor/autograd exercises, the small CTC model, and unseen-audio scoring from `Zero/PLAN.md`.

Learn why a waveform becomes framed spectral energy; why a model emits framewise probabilities; and how CTC handles unknown frame-to-character alignment. A bidirectional Zero encoder may be useful offline but does not establish streaming capability.

Deliverable: reproducible model manifest, checkpoint, transcript fixtures, and error report. Record absent capabilities explicitly.

### M1: measure the floating-point CPU baseline

Separate loading, preprocessing, encoder/head, decoding, and transcript serialization. Measure peak process memory from process start as well as steady loaded memory. Keep clip order, duration, batch size one, and thread count fixed.

Learn tensor storage, views versus copies, activation lifetimes, resident memory, allocator peaks, and the difference between compute throughput and memory traffic.

Deliverable: a baseline report identifying the largest measured costs. Process RSS includes non-model allocations; a weights-only estimate is supporting context, not the headline memory result.

### M2: compare INT8

Change only the supported weight representation. Keep data, preprocessing, decoder/search, checkpoint lineage, runtime, device, and endpoint settings fixed. Any calibration clips come from train/dev.

Learn `weight approximately equals scale * (integer - zero_point)`, per-channel scales, saturation, and accumulation precision. Record which operators execute as integer operations, which retain floating point, and whether the runtime stores full expanded copies.

Deliverable: paired accuracy and runtime results for floating point versus INT8. No QAT, new tokenizer, new cache policy, beam change, or extra verifier is introduced in this comparison.

### M3: decide and replicate

Keep, reject, or park INT8 using the gates below. Repeat a successful candidate on an untouched slice before claiming a general improvement. A result that is statistically underpowered remains provisional.

If activation or allocation costs dominate, propose ASR-MEM-02 for buffer reuse. If low-bit accuracy becomes the limiting factor, propose a separate QAT experiment. If packed weights expand at load, propose a separately profiled native-kernel experiment.

### M4: transfer to Tiny streaming

After Tiny has a causal encoder, test bounded state, partial updates, commit/reset behavior, and real-time audio pacing. Re-run the memory comparison because cache, input chunking, and activation shapes differ from offline Zero.

Test 10-minute sessions first; then 30 and 60 minutes where supported. Include pauses, silence, interruptions, and code-switches. Do not classify an offline INT8 win as a streaming win without this stage.

## 4. Budget and fixtures

Initial profiling pilot: at most 30 minutes wall time per variant on one device, excluding separately recorded model loading/export. Use a small fixed dev fixture set, at most five minutes of audio, and three repeated warm passes where the budget permits. The pilot establishes feasibility and instrumentation, not release-quality accuracy.

Do not truncate fixtures silently to meet the budget. Mark an incomplete run incomplete. Promotion-set size and a separate run budget are declared after baseline variance is known.

Fixture manifest fields:

- clip ID and audio hash;
- reference transcript hash and data/source license;
- split and speaker/session grouping;
- language and output-script policy;
- duration, sample rate, channels, and microphone/acoustic condition;
- noise, silence, name/number, and code-switch tags;
- preprocessing and normalization revision.

Group split membership by speaker/session where appropriate to avoid near-duplicate leakage. Preserve original audio and references. Synthetic stress tests are labeled separately from real speech.

## 5. Memory accounting

| Measurement | Meaning |
|---|---|
| Download bytes | Compressed transfer artifact |
| Installed bytes | Local weights, metadata, tokenizer/frontend assets |
| Parameter bytes | Resident representation, including expanded copies |
| Idle loaded memory | Process memory after load, before audio |
| Peak process memory | Maximum measured process memory, including initialization |
| Warm workload peak | Maximum measured during the fixed warm workload |
| Accelerator memory | Allocated/reserved peaks with backend and scope identified |
| Streaming state | Retained cache, recurrent state, audio queue and transcript buffers |

Record process-tree scope and sampling interval. Include a metric's units: bytes, decimal MB, or binary MiB. Short allocation peaks can be missed by polling; disclose that limitation. GPU work must complete before recording its duration or peak. Framework allocator counters may omit native-runtime allocations.

On Apple Silicon, process and device reports can describe overlapping shared memory. Do not sum them. Compare like-for-like measurements on the same hardware. Each device has its own baseline; an M5 publication is not evidence for the user's Mac.

## 6. Accuracy and timing gates

Freeze tolerances before running. Starting proposals, adjustable before execution with a written rationale:

- Peak process memory improves by at least 20% in the matched CPU workload.
- Per-language WER and CER point estimates worsen by no more than 0.2 absolute percentage points on supported promotion slices.
- The upper bound of a declared paired uncertainty interval must also stay within the accepted accuracy margin; an interval merely covering zero is insufficient.
- Names/numbers, noisy speech, code-switching, and silence have separate reported results and preregistered tolerances; missing slices prevent broad promotion.
- Warm p95 latency worsens by no more than 5%; a first usable Tiny release must also meet its real-time requirement.
- Streaming commits preserve timestamp ordering, explicit reset, native scripts, and transcript provenance. Measure state growth after warm-up over the supported session duration.

For Tiny, record speech-onset-to-first-partial, true speech-end-to-commit, endpoint-signal-to-commit, partial revision rate, and application insertion delay separately. Declare the speech-boundary annotation method and endpoint policy. Forced and automatic endpointing results are separate rows.

Report WER/CER with exact normalization and denominators, false-word insertions during silence, and unsupported capabilities. Keep verbatim recognition separate from optional polishing. Energy is optional until a credible meter exists; CPU utilization alone is not an energy measurement.

## 7. Result record template

```yaml
experiment_id: ASR-MEM-01
status: planned
hypothesis: lower peak CPU runtime memory using INT8 weights
baseline_checkpoint_hash: pending
candidate_checkpoint_hash: pending
source_revision: pending
runtime_and_version: pending
operator_precision_map: pending
device_and_os: pending
cpu_threads: pending
calibration_manifest_hash: pending
evaluation_manifest_hash: pending
normalization_revision: pending
mode: pending
endpoint_policy: pending
memory_scope_and_sampler: pending
wall_clock_budget_minutes: 30
results: null
decision: pending
```

Compare separate rows for baseline and candidate; do not populate unavailable results with zero. Include per-clip outputs, error counts, timings, memory samples, failures/exclusions, and hashes. Keep checkpoints/artifacts out of documentation commits unless explicitly intended.

## 8. Later hypotheses and hardware scope

After INT8, try one change per experiment: buffer reuse, INT4 selected layers, QAT recovery, tile-local unpacking, or selective extra decoding. Low-bit storage is not inherently low-bit execution; sparse zeros do not inherently skip computation.

The RTX 2060 6GB is a target for Zero/Tiny training and profiling with measured batch sizes. It is not a promised full recovery-training device for a 600M-parameter teacher. Training memory includes master weights, gradients, optimizer state and activations; a tiny inference package says little about that cost.

Study and independently implement public concepts. External models are references; only explicitly approved, license-compatible open weights may become declared initialization material. No provider API, external ASR runtime, generated labels, or teacher pipeline is needed to complete this experiment.

## 9. Recursive and extreme-precision follow-ups, recorded 2026-10-14

See [Recursive and Low-Bit ASR Research](RECURSIVE_AND_LOW_BIT_ASR_RESEARCH_PLAN.md) for ASR-REC-01/02, ASR-STATE-01, ASR-EXIT-01 and ASR-PREC-01. These do not replace M0-M4 or ASR-MEM-01's first floating-point/INT8 hypothesis.

Weight sharing lowers unique parameters, not necessarily block work, saved activations or per-depth streaming caches. Measure matched-compute and matched-parameter controls separately. Export can duplicate shared weights; measure the deployed artifact rather than assuming framework sharing survives.

Sensitivity-aware sub-1-bit ASR and confidence-based early exits already have prior art. Any project-specific contribution must be established through held-out Indic recognition, critical-token accuracy, calibrated false-exit/false-commit rates and bounded local execution.

No large-model distillation or QAT job is authorized. Source-derived parameters, elapsed GPU allocations, host memory, transfer/replay cost and actual operator precision remain independent evidence fields.

## 10. Colab Scope and Promotion Ordering, 2026-10-20

The RTX 2060's 6 GB is not the training ceiling. [Resumable Colab Experiments](COLAB_RESUMABLE_EXPERIMENT_WORKFLOW.md) permits planning larger owned controls on actually assigned hardware, subject to data permission and a separately authorized compute/storage/cost budget. No particular accelerator, complete large-model reproduction or paid allocation is promised.

Keep ASR-MEM-01's first floating-point/INT8 question isolated. An offline Zero memory lab can follow unseen-audio evaluation; live dictation claims additionally require Tiny's fixed-depth bounded streaming baseline. Product-facing shared-depth/adaptive/diffusion results must be compared against that streaming control, not an unrelated completed-WAV throughput number.

Record whether weights are expanded at load, reconstructed per layer/tile or consumed by native integer kernels. Aurora's compact INT8 artifact uses floating-point dequantized linear operations; its precision-specific benchmark results do not prove the same memory/speed behavior on our runtime or Indic data.

The [selective-refinement plan](SELECTIVE_REFINEMENT_AND_DIFFUSION_RESEARCH_PLAN.md) adds candidate-coverage, non-escalated-error and bounded-source-retention gates. Diffusion and extreme precision remain optional hypotheses, not architecture requirements or substitutes for profiling. Checkpoint memory during training, inference working memory and durable checkpoint size remain different quantities.

All status/results remain planned/unrun unless a separately authorized run produces an attributable report. This supplement starts no training, download, export, benchmark or recovery test.

## 11. ASR-MEM-02 Definition and Optional Lifetime Follow-ups, 2026-10-23

[Memory Lifetime and Bounded Repair Research](HATCHZIP_INSPIRED_MEMORY_LIFETIME_RESEARCH.md) now specifies the buffer-reuse follow-up already proposed in M3. ASR-MEM-01 still changes only floating-point versus supported INT8 representation; do not mix lifetime, chunk, decoder or QAT changes into that result.

ASR-MEM-02 freezes checkpoint, precision, frontend, causal/chunk policy and decoder, then changes one measured copy or temporary lifetime. Preserve required overlap/history and wait for the last asynchronous consumer before reuse. Incremental feature caching is a separate subtrial with causal frame/offset parity checks.

SHR-LIFE-PACK-01 is a later fixed-representation expansion/packed-operator comparison, not permission to change bit width simultaneously. SHR-LIFE-REPAIR-01 uses existing repair controls to measure retained evidence versus correction opportunity; source expiry must be explicit.

Report actual peak simultaneous allocations, not the sum of unrelated stage peaks. Memory retained by allocators, expanded weights, scratch/tables, source buffers, state and queues all count. Bounded inference RAM is distinct from user-requested recording storage. All follow-ups require separate authorization and remain planned/unrun; no baseline fit or execution result is implied.
