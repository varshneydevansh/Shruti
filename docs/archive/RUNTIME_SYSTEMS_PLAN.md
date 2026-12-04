# Shruti Runtime and Systems Plan

## 1. Runtime tiers

| Runtime | Zero | Tiny | Small | Core |
|---|---|---|---|---|
| PyTorch | required | required | required | required |
| ONNX Runtime | optional | required | required | candidate |
| C++ native service | later | prototype | required | required |
| Core ML / MLX | no | prototype | candidate | candidate |
| LiteRT | no | prototype | candidate | no |
| WebGPU/WASM | no | research | research | no |
| CUDA/TensorRT | profiling | candidate | required | required |

## 2. Performance workflow

~~~text
measure
  -> identify CPU/GPU/memory bottleneck
  -> form hypothesis
  -> change one variable
  -> compare accuracy and performance
  -> keep or reject
~~~

Never introduce custom kernels before profiling shows that framework/runtime kernels are the bottleneck.

## 3. Hardware concepts

- CPU caches, SIMD, threads, and memory layout.
- GPU global/shared/register memory.
- warps/wavefronts and occupancy.
- tensor cores and supported precision.
- host-to-device transfer.
- kernel launch overhead and fusion.
- CUDA graphs for stable repeated inference.
- static versus dynamic shapes.
- quantization calibration and accumulator precision.

## 4. RTX 2060 development boundary

The 6GB RTX 2060 is appropriate for Zero, many Tiny experiments, small batches, mixed precision, quantization tests, and profiling. It is not the expected full-training device for Small or Core.

## 5. Deployment principle

The model package includes:

- weights and license;
- frontend/tokenizer configuration;
- supported language/runtime matrix;
- expected RAM/VRAM;
- benchmark results;
- known failure modes;
- checkpoint and source commit hashes.

## 6. Open-weight runtime candidate gate

Only approved open weights may enter a Shruti experiment. The runtime and application may not depend on an external hosted API, processor package, reference implementation, generated labels, teacher outputs, or verifier.

For each candidate record:

- total and active parameters, including embedding tables and modality frontends;
- streaming support rather than short-clip support alone;
- maximum audio duration and cache growth;
- partial/committed transcript behavior;
- timestamp and confidence support;
- supported precision and peak sustained memory;
- real-time factor after a realistic warm session;
- per-language CER/WER and code-switch behavior.

Short-audio multimodal success is not evidence of device dictation readiness.

## 7. Encoder compression research

See [ternary ASR compression research](PARAKEET_REDUX_COMPRESSION_RESEARCH.md) for the external evidence, limits and owned ASR-COMP-01 experiment. Compare baseline precision, INT8 and then ternary encoder variants with matched recognition and streaming evaluation. Packed weight storage and packed execution are separate requirements. Report peak RAM, activation/state costs, unpacking overhead and sustained performance in addition to checkpoint size.

Parameter ranges do not determine device eligibility: measured quality, latency, storage, memory and power do. Do not promote noisy-speech regressions on the strength of clean-audio throughput.

## 8. Runtime memory milestone

[Phonon-2 and MAI streaming research](PHONON_2_AND_MAI_STREAMING_RESEARCH.md) motivates [ASR-MEM-01](ASR_MEMORY_EXPERIMENT_PLAN.md). The first experiment profiles a working owned baseline and changes only its weight representation to INT8 where the selected runtime supports it. A separate experiment may change buffer allocation or cache policy after profiling identifies those costs.

Account for download bytes, installed bytes, resident weights, frontend/encoder activations, decoder and streaming state, scratch buffers, runtime overhead, and initialization peaks. Measure CPU process memory and accelerator allocations independently. On Apple Silicon, shared memory reports may overlap; do not sum them into an invented total.

Packed on-disk weights do not establish packed execution. Record whether the backend expands the full encoder at load, unpacks tiles while computing, or executes native integer kernels. An INT8 export that silently runs floating-point operations does not establish integer compute or lower runtime memory.

Profile CPU first for broad device reach, then repeat on the RTX 2060 and the actual Mac with separate baselines. Record the Mac chip and memory rather than borrowing a benchmark machine's specifications. Low precision in inference does not imply equally small training memory: gradients, master weights, optimizer state, and activations remain additional costs.

## 9. Shared-depth execution and state ownership

Research plan: [Recursive and Low-Bit ASR](RECURSIVE_AND_LOW_BIT_ASR_RESEARCH_PLAN.md), recorded 2026-10-14.

Parameter sharing across depth does not establish shared state across audio time. Define each logical pass's attention/convolution history and what happens when a shallow chunk is followed by a deeper chunk. Candidate bounded replay, all-depth state upkeep or separate refinement must be measured, not hidden in an average loop count.

Adaptive compute has maximum depth, lookahead and p95 deadline limits. Budget exhaustion returns a declared partial/uncertain state when necessary; it cannot force commitment. Keep compute-exit reasons separate from transcript-commit reasons and retain correction/source offsets.

Measure unique/serialized weights, export duplication, activations, per-pass cache, controller overhead, replay, warm/cold latency and sustained memory. Calibrate each deployed precision/depth combination; confidence can change even when aggregate WER appears unchanged.

Frozen-layer adapter training is a separate memory-management topic. Offloading moves costs to RAM/storage and transfers; it is not compact inference. Begin with an owned small loop and proven gradient flow before investigating training orchestration. No external framework or speech pipeline is selected by this plan.

## 10. Streaming-First Controls and Resumable Colab, 2026-10-20

Read [the corrected selective-refinement queue](SELECTIVE_REFINEMENT_AND_DIFFUSION_RESEARCH_PLAN.md) and [the resumable Colab workflow](COLAB_RESUMABLE_EXPERIMENT_WORKFLOW.md). Zero's unseen-audio result is followed by a fixed-depth bounded streaming control before product-facing adaptive-depth/diffusion comparisons. Offline learning/profile exercises remain valid but cannot establish live dictation performance.

Colab is optional training/ablation compute, not the laptop's deployment backend. Record actual GPU/VRAM/software, permitted data and per-session/cumulative budgets; use the same repository-owned implementation locally and in the notebook. A successful cloud run does not establish CPU/Mac responsiveness or battery behavior.

The proposed recovery contract saves complete training/data/RNG state at optimizer boundaries and publishes immutable, validated generations with a completion marker. Do not assume Drive atomicity or a sampler pointer's equivalence under worker prefetch. A hardware/precision/batch change is a parent-linked branch, not an invisible exact resume. Weights-only loading is initialization.

Keep an allocation/progress ledger outside rollback-only checkpoint state so recovering an older checkpoint cannot erase already consumed GPU time, storage or cost. Count replayed data and lost updates. A session restart must not reset a cumulative budget.

Selective repair retains only a bounded, permissioned source horizon. Preserve source intervals and revision mappings when token counts change. If evidence expires, report uncertainty rather than extend recording silently. Training checkpoint recovery is not capture recovery or permission to commit text.

Diffusion, adaptive routing, shared-depth exits and packed low-bit kernels remain isolated experiments with maximum work/state/deadline limits. No backend, operator set or neural architecture is selected by this supplement; no job or recovery test has run.

## 11. Pocket/Phonon, Owned Alignment and Voxtral Research, 2026-10-20

Status: planned specifications and experiments only; no runtime implementation or measurements. See [Pocket/Gradium](POCKET_TTS_AND_GRADIUM_PHONON_RESEARCH.md), [owned CTC alignment](CTC_FORCED_ALIGNMENT_PLAN.md) and [Voxtral 3](VOXTRAL_3_STREAMING_RESEARCH.md).

### ASR remains the control

Preserve the fixed bounded Tiny streaming baseline. Do not import a speech engine, aligner, SDK, processor, external codec implementation or teacher outputs. Only individually approved open weights may enter under the existing lock; ordinary tensor/audio primitives remain plumbing.

For streaming experiments, budget retained acoustic context, decoder state, contextual vocabulary, pending alternatives and repair queues separately. Declare maximum lookahead, retries, queue depth and cancellation behavior. Exhaustion must produce an uncertain/alternative result rather than unbounded waiting. User-requested recording/history storage has a separate retention/quota contract; bounded model state does not mean all application storage is constant.

Instrument capture, feature/chunk readiness, compute, queueing, first partial, stable commit and end-of-turn independently. Configured target delay is not end-to-end latency. A wait decision, CTC blank, VAD result and conversational completion are different states. Model-frame cadence is represented audio duration, not time spent computing it.

Context updates need version, scope, provenance, invalidation and size/work limits. A document may suggest words but cannot authorize replacement of unsupported acoustic evidence. Keep a context-free control and log context-induced changes.

### Optional known-text alignment

Use the owned checkpoint/frontend/vocabulary and independently supplied text. Keep alignment artifacts separate from the live transcript schema. Preserve frame-to-original-sample transforms through resampling, padding, encoder stride and crop origins. Offline full-context alignment is not streaming evidence or proof that supplied words were spoken.

Rolling score rows do not eliminate backpointer, emission or acoustic-activation memory. Measure bounded clips before proposing chunking/recomputed traceback. Cache keys include source audio/text, checkpoint, frontend, vocabulary/blank, context and configuration. Invalidate derived segments on any relevant revision; cached timings cannot bypass review or eligibility.

### Future synthesis and playback

Budget text/normalization, acoustic backbone, sampler evaluations, audio decoder, precision, caches, output buffers and playback together. A tiny downloadable checkpoint is not a complete resident-memory result. TTS latent cadence must not redefine ASR chunking.

Own session IDs, cache reset/disposal and bounded output queues. Cancelling synthesis and cancelling already queued playback are distinct operations. Drop stale-session audio and measure actual stop latency. Backend parity needs declared numerical/quality tolerances rather than identical random noise across Python/native paths.

Reuse the existing resumable Colab workflow only after an authorized experiment has actual device fit and data/voice cloud permissions. An inference/EMA export is not a full-state training resume. No model, voice, codec or compute approval is created by this supplement.

## 12. Typed Decision Runtime and Capability Evidence, 2026-10-22

[Shared Local Decision v0](SHARED_DECISION_CONTRACT_V0.md) is design only; no shared neural model, schema implementation or backend is selected.

Keep acoustic and aKriti visual adapters separate. Share envelope/lifecycle/evaluation utilities where useful. Start with deterministic/small task heads, not a 0.8B language model per audio chunk.

Capability metadata distinguishes unknown, publisher/metadata-inferred, runtime-loaded and independently evaluated support. Declare native streaming, final-file recognition, display preview, timestamps, language quality and backend/precision separately.

Cache keys bind source/session/horizon, ordered options/task, frontend/decoder/model/precision, context, calibration and privacy scope. Prediction and policy caches differ. Repeated-state benchmarks do not establish fresh-audio speed. Bound cache/queue/retry/lookahead work and reject stale/cancelled/deleted-source results.

Measure feature/candidate generation, head, criticality detector, any general model, replay/state rebuild, merge and insertion. Extra resident models and scratch/startup peaks remain costs when escalation is rare. Budget exhaustion does not authorize cloud fallback or extended recording.

Profile an owned local control before custom kernels. Record actual CPU/Mac/backend and memory scopes; a publisher's low-memory training example does not prove RTX 2060 fit. Authorized Colab retains complete-state resume and cumulative-budget requirements, never replacing local deployment evidence.

General question/ordinal models, shared weights and distilled low-bit students remain later experiments. Calibration is task/domain/precision scoped, not one universal temperature. No download, training, kernel or benchmark is delivered here.

## 13. Memory Lifetime and Packed Execution, 2026-10-23

See [the memory-lifetime research plan](HATCHZIP_INSPIRED_MEMORY_LIFETIME_RESEARCH.md) for the archive-processing analogy and FlashAttention, Emformer, T-MAC and Folding Attention references. These motivate experiments, not dependencies or selected architecture.

- ASR-MEM-02 formalizes the existing buffer-reuse follow-up: profile allocation owners, aliases, last consumers and asynchronous completion, then change one lifetime at fixed precision/context.
- SHR-LIFE-PACK-01 compares a fixed quantized representation's expansion policy, tile scratch or compatible integer/lookup execution only when profiling justifies it. Different bit widths or QAT are separate comparisons.
- SHR-LIFE-REPAIR-01 extends SHR-REPAIR-01 with explicit audio/feature/state retention and expiry. Cached state is not arbitrary replay evidence; expired evidence yields uncertainty, not fabricated correction.

Keep inference reuse, durable session recovery and training checkpoints distinct. Original audio/model artifacts are not destructively consumed; recording retention has a separate permission/quota contract. Transcript commit does not establish acoustic truth or automatic eviction safety.

Start with Zero unseen-audio and Tiny fixed bounded streaming, then profiling/INT8 and one isolated follow-up. Count startup, peak simultaneous allocations, source retention, queues, replay, lookup/unpack work and cold model residency. Preserve ASR-first ordering; TTS, general models and custom kernels do not block first dictation. All cards remain planned and unrun.
