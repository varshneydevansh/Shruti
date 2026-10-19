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
