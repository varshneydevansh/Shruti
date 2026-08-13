# Shruti Tiny Specification

## Target

- 15M-50M parameters;
- streaming CTC or transducer candidate;
- bounded cache;
- local-first;
- English/Hindi or another explicitly evaluated pair before broader claims.

## Runtime

- PyTorch research;
- ONNX Runtime first deployment;
- Core ML/LiteRT candidates;
- WebGPU/WASM research only after native targets.

## Metrics

- first partial latency;
- commit latency;
- real-time factor;
- peak memory;
- package size;
- partial revision rate;
- CER/WER and code-mixed CER.

## Non-goals

- meeting summaries;
- broad speaker diarization;
- unrestricted voice actions;
- silent background recording;
- TTS.

