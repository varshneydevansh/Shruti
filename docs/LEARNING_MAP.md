# Shruti Learning and ML Systems Map

This map turns each concept into a project artifact. Reading is useful only when followed by an implementation, measurement, or explanation.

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

