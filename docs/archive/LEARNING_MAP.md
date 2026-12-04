# Shruti Learning and ML Systems Map

This map turns each concept into a project artifact. Reading is useful only when followed by an implementation, measurement, or explanation.

## 2026-10-23 Systems Learning Supplement

Detailed sequence and source map: [Memory Lifetime and Packed Execution](HATCHZIP_INSPIRED_MEMORY_LIFETIME_RESEARCH.md). Keep the existing Zero -> bounded Tiny -> profile/INT8 -> optional repair order. Reading or toy code is not recognition/deployment proof.

| Concept | Why it matters | Proposed owned learning artifact |
|---|---|---|
| Liveness, aliasing and asynchronous dependencies | A buffer can be reused only after its last consumer finishes | Allocation timeline and one fixed-precision ASR-MEM-02 comparison |
| STFT/resampler overlap and ring buffers | Incremental work must preserve acoustic frames, offsets and causal normalization | Same-context frame comparison before a separate caching experiment |
| Arithmetic intensity and cache/SIMD tiling | Fewer FLOPs or bits may not reduce actual data movement/time | Fixed-shape toy matrix trace, then measured acoustic-layer bottleneck |
| Packed scales, unpacking and accumulators | Small files may expand or require expensive scratch/tables | SHR-LIFE-PACK-01 representation and operator-parity report |
| Evidence dependencies, queues and expiry | Reclaiming audio can remove a later correction opportunity | SHR-LIFE-REPAIR-01 bounded-horizon failure and risk/coverage report |
| Journaling versus live reuse | Durable recovery is different from finishing an in-memory operation | Written separation of session recovery, training checkpoint and transcript commitment |

Hatchzip supplies the lifetime analogy; FlashAttention, Emformer, T-MAC and Folding Attention supply existing IO/cache/low-bit/ASR prior art. Detailed algorithm review is still needed. All artifacts are proposed, not implemented. Custom kernels, TTS or a universal model must not displace the first working ASR control.

## 1. Chronological concept path

| Order | Concept | Shruti use | Required artifact |
|---:|---|---|---|
| 1 | Python, NumPy, arrays, broadcasting | manipulate waveforms/features | waveform notebook |
| 2 | linear algebra, vectors, matrices | features, projections, matmul | matrix-shape walkthrough |
| 3 | sampling, Nyquist, aliasing | audio capture/resampling | resampling experiment |
| 4 | complex numbers, sinusoids | Fourier representation | generated-tone notebook |
| 5 | FFT and STFT | spectrogram frontend | owned STFT comparison |
| 6 | windows and leakage | stable frequency estimates | Hann/no-window plot |
| 7 | Mel scale and log energy | speech features | log-Mel implementation |
| 8 | probability and log likelihood | model output/loss | token probability notebook |
| 9 | PyTorch tensors and autograd | train the network | tiny autograd lab |
| 10 | gradient descent and optimizers | learn weights | convergence experiment |
| 11 | convolutions | local acoustic patterns | Conv1D/Conv2D feature model |
| 12 | RNN/GRU | temporal baseline | BiGRU encoder |
| 13 | CTC and dynamic programming | transcript alignment | CTC toy example |
| 14 | CER/WER and edit distance | model evaluation | deterministic evaluator |
| 15 | attention and Conformer | local plus global context | small Conformer block |
| 16 | masking, padding, batching | efficient variable audio | collator and mask tests |
| 17 | mixed precision | fit training in VRAM | FP32/FP16 stability report |
| 18 | GPU memory hierarchy | understand bottlenecks | profiler memory timeline |
| 19 | CUDA execution, warps, occupancy | kernel performance | matmul/profile lab |
| 20 | streaming chunks and caches | real-time Tiny model | state-equivalence test |
| 21 | quantization | device deployment | FP16/INT8 quality table |
| 22 | ONNX/Core ML/LiteRT/WebGPU | portable inference | runtime package card |
| 23 | distillation/adapters | compress/adapt later tiers | controlled experiment |
| 24 | batching and scheduling | server/on-prem Core | throughput/latency study |

## 2. Cheng-style systems laboratories

These side laboratories build the exact foundations needed for ML systems and GPU work:

### Autograd laboratory

Implement scalar autograd, then tensor-shape tracing. Learn computational graphs, reverse-mode differentiation, saved intermediates, and gradient accumulation.

### Matmul laboratory

Implement:

1. NumPy/PyTorch reference;
2. tiled CPU version;
3. simple CUDA or Metal kernel later;
4. benchmark and profiler comparison.

Measure arithmetic intensity, memory bandwidth, cache reuse, occupancy, and numerical error.

### FFT laboratory

Implement a direct DFT for understanding, then radix-2 FFT for structure. Compare against a trusted library on tones and real speech. Shruti production code may use optimized FFT libraries; the owned implementation is a learning artifact.

### CTC laboratory

Enumerate paths for a tiny example, collapse blanks/repeats, compute forward probability, then compare against PyTorch CTC loss.

### Streaming equivalence laboratory

Run the same audio offline and chunked. Explain every difference caused by context, padding, feature framing, or state reset.

## 3. Framework and language progression

~~~text
Python + NumPy
  -> PyTorch model/training
  -> profiler and CUDA concepts
  -> C++ runtime boundary
  -> ONNX/Core ML/LiteRT/WebGPU packages
  -> custom kernels only after a measured bottleneck
~~~

vLLM, SGLang, and TensorRT-LLM are useful systems references for batching, memory, scheduling, and kernels, but they are not initial ASR dependencies. Speculative decoding and KV-cache optimization apply only if a later Shruti decoder actually has those structures.

## 4. Portfolio evidence

The strongest public artifacts will be:

- an explained STFT/log-Mel implementation;
- a from-scratch CTC recognizer;
- an autograd or matmul laboratory;
- a GPU profiler report with a measurable optimization;
- offline/streaming equivalence tests;
- an INT8 deployment report showing speed, memory, and CER/WER;
- an upstream contribution to PyTorch, MLX, ONNX Runtime, llama.cpp, or a speech runtime based on an issue proven by profiling.

## 5. Later TTS and pronunciation laboratories

See [TTS Normalization and Small-Model Research](TTS_NORMALIZATION_AND_SMALL_MODEL_RESEARCH_PLAN.md). These laboratories complement, rather than reorder, the ASR-first path.

| Order | Concept | Owned exercise | Required explanation |
|---:|---|---|---|
| T1 | Unicode, locale and typed parsing | Distinguish an amount, date, identifier, phone number and unit before pronunciation | Why equal-looking digits can require different spoken forms |
| T2 | Forward versus inverse normalization | Keep original text, spoken plan and dictation display format separate | Why pronunciation expansion must not edit the source or imply a lossless inverse |
| T3 | Duration and monotonic alignment | A tiny text-to-audio alignment exercise | How text positions map to generated frames and source highlighting |
| T4 | Acoustic latents and waveform decoding | Explain the model/decoder boundary and sample rate | Why a compact acoustic model is not the complete memory or compute budget |
| T5 | Flow matching and Euler integration | Learn a toy conditional generation trajectory before speech-scale training | Why sampling steps and classifier-free guidance change execution cost |
| T6 | Fine-tuning and initialization | Design a controlled comparison on eligible data, without running it by default | Why adapting pretrained weights is not training from scratch or merely quantizing a teacher |
| T7 | Human and automatic evaluation | Design cases with wrong numbers, units, names and negation | Why round-trip ASR WER and one listener cannot establish synthesis correctness/naturalness |
| T8 | Native versus browser execution | Specify CPU/WASM and GPU backends, cancellation and bounded buffers | Why download size, total generation speed and first-audio latency are different measurements |

These are proposed learning artifacts, not completed lessons. No external implementation or teacher-generated corpus is adopted; open-weight experiments require the ownership/licensing gate.


## 6. Resumable Compute and Controlled Refinement Laboratories, 2026-10-20

Use [the Colab workflow](COLAB_RESUMABLE_EXPERIMENT_WORKFLOW.md) and [the corrected research sequence](SELECTIVE_REFINEMENT_AND_DIFFUSION_RESEARCH_PLAN.md). Colab is an optional place to execute the same owned implementation, not a replacement for understanding it or for measuring local inference.

| Concept | Proposed exercise | Explanation the learner should be able to give |
|---|---|---|
| Optimizer dynamics and accumulation | Tiny-loop complete checkpoint versus weights-only restart | Why equal weights can produce a different next update |
| Randomness, sampling and augmentation | Save acknowledged sample progress and explicit RNG/augmentation state | Why one seed or a prefetched iterator index cannot establish exact continuation |
| Consistent durable publication | Interrupt an upload and recover a prior complete generation | Why cloud-file existence is not a valid checkpoint contract |
| Portability versus reproducibility | Declare a parent-linked hardware-change branch | Why another GPU or precision may continue learning without bitwise agreement |
| Causal streaming | Compare incremental execution with the same-context batch reference | Why completed-file throughput and future-aware normalization cannot prove dictation latency |
| Parameter tying and logical depth | Compare distinct blocks with consecutive reuse, then separately add intermediate CTC | Why fewer unique parameters does not imply fewer operations or trustworthy exits |
| Candidate coverage and selective risk | Audit correct candidates and missed non-escalated errors before refinement | Why a reranker cannot recover a missing answer and why confidence needs calibration |
| Masked/diffusion decoding | After ordinary controls, design one bounded acoustic-refinement comparison | Why parallel token updates can still lose to a simpler CTC path in total cost |

These are future learning artifacts. No recovery test, training, profiling or evaluation was run by adding this map. Keep owned code/data, explicit execution budgets and target-device promotion gates intact.

## 7. Own CTC Alignment, Streaming Decisions and Later TTS, 2026-10-20

These are future learning links, not new prerequisites before the owned ASR baseline. Read [alignment](CTC_FORCED_ALIGNMENT_PLAN.md), [Voxtral](VOXTRAL_3_STREAMING_RESEARCH.md) and [Pocket/Gradium](POCKET_TTS_AND_GRADIUM_PHONON_RESEARCH.md).

| Concept | Owned exercise | Why it belongs here |
|---|---|---|
| Recognition versus alignment versus synthesis | Explain audio-to-unknown-text, known-text-to-times and text-to-audio with different inputs | Similar modalities do not imply the same objective or evidence |
| CTC blanks and repeated units | Hand-construct reachable/unreachable paths including adjacent repeats | Learn topology before changing the recognizer target |
| Dynamic programming in log space | Implement maximum-path search/traceback on synthetic emissions; contrast path maximum with path sum | Connect recurrence, numerical stability, initialization and explicit failure |
| FFT/log-Mel and sample geometry | Track window/hop, padding, resampling and encoder stride back to source samples | Feature indices are not timestamps without a transform |
| Mismatch and calibration | Include incorrect but feasible supplied text and audit accepted proposals | A high conditional score does not verify the words |
| Streaming commitment | Compare fixed waits with one bounded uncertainty signal before learned policies | Learn when to expose text separately from what the text is |
| Context and critical risk | Build no/correct/irrelevant/confusable context fixtures with independent labels | A prior must be allowed to lose to acoustic evidence |
| Causal receptive fields and sequence rate | Count actual future context across layers, convolution and pooling | Local lookahead per layer can accumulate; fewer frames can destroy distinctions |
| VAD versus turn completion | Label temporary pauses/resumed speech and compare a silence timer | Activity, stable transcript and conversational end are distinct |
| Continuous acoustic latents | Later reconstruction exercise with an explicit decoder budget | Avoiding discrete codes does not remove compression or reconstruction loss |
| Sampling objectives | Compare actual evaluations per audio second against a float control | One step per frame is not one operation per utterance |
| Optional distillation | Count owned teacher/student data lineage and complete training cost | Small student inference is not cheap teacher training |
| Native execution and playback | Specify buffer ownership, precision, queues, session IDs and cancellation | Complete product latency includes generation and already queued audio |

The report/paper language is not an implementation contract: check actual formulas, branch placement, source scope and model generation. Build one controlled exercise at a time. Ordinary numerical/audio primitives are permitted; outside model code, aligners, generated labels and teacher outputs are not.

ASR remains first. Alignment is an optional follow-up; TTS objectives, voices and native/browser playback are later experiments. Colab can support separately authorized training, not establish local device readiness.
