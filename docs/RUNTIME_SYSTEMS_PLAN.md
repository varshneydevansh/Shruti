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
