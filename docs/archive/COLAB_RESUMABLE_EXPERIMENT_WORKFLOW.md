# Resumable Colab Experiments for Shruti

**Recorded:** 2026-10-20  
**Status:** Proposed workflow; no notebook, training job, checkpoint or recovery test is delivered by this document.  
**Companion:** [Selective Refinement and Diffusion Research](SELECTIVE_REFINEMENT_AND_DIFFUSION_RESEARCH_PLAN.md).

## 1. Colab is compute, not the deployment target

The RTX 2060's 6 GB VRAM is not the project's training ceiling. Use local hardware for learning, small controlled runs and actual device measurements; use optionally authorized Colab compute for larger owned training/ablation workloads. Local-first inference does not require all training to occur on the user's device.

| Task | Proposed environment | Evidence boundary |
|---|---|---|
| PCM, FFT/STFT, log-Mel and autograd exercises | Local CPU/GPU or Colab | Concept mechanics, not ASR quality |
| Zero CTC overfit and unseen-audio control | Local GPU or Colab when the measured configuration fits | Report each milestone separately |
| Tiny architecture, shared-weight, auxiliary-loss or precision comparison | Budgeted Colab/local GPU | No assumed full large-model reproduction |
| Streaming, peak memory, CPU contention and dictation latency | Actual declared deployment device | Colab GPU throughput cannot replace this gate |

GPU type, VRAM, host memory, duration and quotas are observed at run start, not promised. The [official FAQ](https://research.google.com/colaboratory/faq.html) documents variable resources and limits. A paid plan is not a guarantee of a selected accelerator or successful training.

## 2. Authorization and one implementation

Before execution, approve dataset/download scope, accelerator use, per-session and cumulative GPU-time/update/audio-hour limits, storage and any financial ceiling. Stop when a cap is reached. This plan does not authorize purchases, automatic reconnect, unattended continuation or larger model downloads.

The notebook should call the same repository-owned data, frontend, model, training and evaluation implementation as a local run. Pinned numerical/tensor libraries are plumbing; do not substitute an external ASR engine, processor, training recipe implementation, teacher-generated transcript or verifier. Separately approved open-weight initialization requires its own license and lineage manifest.

The interfaces and artifacts below are proposed, not existing runnable commands. Record code revision or an immutable source snapshot, including the actual uncommitted source when applicable. Do not keep the only training implementation inside an edited notebook cell.

## 3. Chronological session procedure

1. Freeze one hypothesis, baseline, configuration and permitted train/development/calibration/test manifests. Split by speaker and recording/session/source groups; keep derived chunks together.
2. Capture actual accelerator, CPU, memory, driver, CUDA, tensor/numerical-library versions, precision, thread and determinism settings.
3. Stage approved shards onto VM-local storage where useful. Hash caches with waveform decoding, resampling, feature, vocabulary and normalization revisions. Avoid hot-loop reads of many tiny files through mounted Drive.
4. Under an explicit budget, run a short fit pilot to choose microbatch/audio-frame limits and accumulation. An OOM is not permission to silently change the experimental control.
5. Train with periodic complete optimizer-boundary checkpoints and per-step progress/resource accounting. Distinguish tiny-set overfitting from unseen-audio recognition.
6. Publish immutable checkpoint generations to approved durable storage. Session-local disk alone cannot support recovery after VM loss.
7. On interruption, validate an eligible complete generation and restore the declared continuation mode. Account for reprocessed or lost work.
8. Evaluate the selected artifact with frozen normalization and confidence policies. Keep final test results out of iterative tuning.
9. Measure the exported model on the actual local target, including causal streaming and application behavior where implemented.

## 4. Proposed artifacts and manifest

~~~text
runs/<run-id>/
  run-manifest.json
  environment.json
  data-manifests/
  progress.jsonl
  checkpoints/<generation-id>/
    training-state
    payload-hashes.json
    generation-manifest.json
    COMPLETE
  evaluation/<evaluation-id>/
    per-recording-results.jsonl
    summary.json
~~~

Minimal proposed manifest fields:

~~~yaml
status: planned
experiment_id: pending
run_id: pending
parent_generation: null
continuation_mode: new_run
code_snapshot_hash: pending
configuration_hash: pending
dataset_and_split_hashes: pending
frontend_and_vocabulary_hashes: pending
normalization_profile: pending
actual_hardware_and_software: pending
training_precision_and_optimizer: pending
effective_batch_and_accumulation: pending
max_session_gpu_minutes: null
max_cumulative_gpu_minutes: null
max_updates_or_audio_hours: null
storage_and_cost_cap: null
cloud_data_approval: pending
checkpoint_interval: pending
results: null
~~~

Pending/null authorization or budget fields block execution; they do not mean unlimited compute. Keep models, audio, credentials and generated run artifacts out of documentation commits. No serializer or checkpoint format is selected here; consume only trusted project-produced state.

## 5. Complete checkpoint semantics

Save model tensors and buffers, shared-parameter topology, optimizer/scheduler state, mixed-precision scaler or explicit disabled state, completed optimizer steps, epoch and cumulative training exposure. Also save Python/NumPy/tensor CPU/GPU RNG states and the data-order, augmentation and committed sampler progress needed by the declared recovery method.

The first contract checkpoints only after a complete accumulated optimizer update, declared scheduler/scaler transitions and gradient clearing, before consuming the next batch. Do not snapshot weights and optimizer state at different steps or serialize tensors while training mutates them.

Interrupted accumulation is discarded; resume the last complete update. Exact mid-accumulation recovery would also need gradients, microbatch progress and matching state and is outside the first milestone.

Record sample/recording IDs and acknowledged data progress. Worker prefetch, random crop/SpecAugment and reshuffling make a raw iterator counter insufficient. Prefer a deterministic sample-order plan and explicit augmentation seeds/state. Otherwise declare epoch-boundary replay and count the extra audio/updates; do not call it exact mid-epoch recovery.

A vocabulary, blank-token, output-unit, frontend or sample-rate mismatch is not a harmless resume. Refuse incompatible state or open a separately declared migration/initialization experiment.

## 6. Publish complete generations, not a fragile latest file

1. Create a unique generation from a consistent local snapshot; retain the previous good generation within the storage budget.
2. Write and hash all payloads, then upload to the approved durable location.
3. During an authorized run, validate remote lengths/hashes or read back the payloads. Publish the generation manifest and COMPLETE marker last.
4. A consumer requires the marker, compatible metadata and matching hashes. Do not trust a latest pointer or file existence alone.
5. If publication is incomplete, fall back explicitly to a prior complete generation and log lost progress. Never overwrite the only usable checkpoint.

Do not assume atomic rename/write behavior across mounted Drive and interrupted synchronization. A completion marker helps identify a candidate generation; validation makes it eligible.

## 7. Three different meanings of resume

| Mode | Requirements | What may be claimed |
|---|---|---|
| Compatible continuation | Restore complete model/training/data/RNG state under the pinned configuration | Recovered training progress; numerical equivalence only to the level actually demonstrated |
| Cross-hardware continuation | Parent-linked child run; explicitly record hardware/software/precision/batch changes and validate compatible state | A documented continuation branch, not a bitwise-identical replay |
| Weights-only restart | Restore eligible weights with newly declared optimizer/data state | Initialization or a new branch, not a full resume |

Even identical hardware and seeds do not guarantee bitwise results when operators or worker execution are nondeterministic. Cross-hardware changes can alter precision availability, kernels and accumulation. Never silently reset the learning-rate schedule, discard optimizer moments or change BF16/FP16 to make a run fit.

Use portable tensor/device mapping where possible, while retaining dtype and architecture checks. Report intentional changes, replayed work and consumed budgets. Different-seed model comparisons still require repeat runs when the allocated evidence budget supports them.

## 8. Cloud privacy and evidence retention

- Upload only licensed, consented and explicitly cloud-eligible recordings/transcripts. Public availability alone does not settle permitted training use.
- Personal dictation, meeting recordings, correction histories and document vocabulary stay local by default. Training eligibility and cloud transfer require separate approval.
- Use scoped transfer locations and avoid broad Drive access when unnecessary. Keep transcripts, secret tokens and private filenames out of notebook outputs and public manifests.
- Record remote-copy retention/deletion responsibilities; deleting a local file does not erase cloud copies or untrain a checkpoint.
- Streaming refinement uses bounded audio/feature buffers with an explicit retention horizon and permission policy, not permanent recording of every utterance.
- Training checkpoint recovery is not live capture/session recovery. It does not authorize microphone recording or redefine ShrutiTranscript commit/correction semantics.

## 9. Planned recovery laboratory and learning concepts

SHR-COLAB-RESUME-01 compares a tiny owned loop with safe-boundary interruption, interruption during accumulation and incomplete checkpoint publication. Compare acknowledged sample/update progress, next-update behavior and losses/weights under declared equality or tolerance rules. Test hardware-change continuation separately if suitable resources are available. Nothing in this lab has run by writing this plan.

| Concept | Why it matters |
|---|---|
| Optimizer state and gradient accumulation | Weights alone do not reproduce the next training update |
| RNG streams and data ordering | Dropout, augmentation and sampling can diverge after restart |
| Transaction-like artifact publication | A partially uploaded checkpoint must not become the latest usable state |
| Reproducibility versus portability | Loading on another GPU does not establish identical arithmetic |
| Budget accounting | Replayed data and repeated sessions are real training work |
| Measurement boundaries | Cloud training progress is not evidence of local dictation latency |

Record source/data/config hashes and recovery results before calling the workflow proven. The [Colab FAQ](https://research.google.com/colaboratory/faq.html), accessed 2026-10-20, is the resource/I/O reference; checkpoint semantics above are our proposed engineering contract.
