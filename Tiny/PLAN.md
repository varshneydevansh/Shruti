# Shruti Tiny Chronological Plan

## Phase 1: establish the baseline

- Freeze a working Zero evaluation set.
- Select a Tiny architecture under a fixed size/latency budget.
- Preserve the same preprocessing and transcript contracts where possible.

## Phase 2: streaming encoder

- implement chunked features;
- bounded left context;
- cache reset and end-of-utterance behavior;
- offline/streaming equivalence tests.

## Phase 3: live transcription

- microphone capture;
- VAD;
- provisional versus committed text;
- cancellation and visible recording state.

## Phase 4: device optimization

- profile CPU/GPU;
- export ONNX;
- FP16/INT8 experiments;
- static-shape and dynamic-shape comparison;
- package-size measurement.

Follow [ASR-MEM-01](../docs/ASR_MEMORY_EXPERIMENT_PLAN.md) for the matched baseline, memory accounting, fixed evaluation slices, and INT8 acceptance gate. Carry its measurements into live dictation: first partial from speech onset, stable commit latency, automatic endpointing, and bounded state over sustained sessions. Do not infer streaming performance from fast audio-file processing.

Lower-bit execution is a later ablation. A compact download that expands into a dense encoder must declare that expansion and its actual RAM/VRAM cost.

### Phase 4.1: compact architecture ablations

- compare the owned acoustic frontend against a lightweight projection only after the Tiny baseline passes;
- measure per-layer embedding capacity only under the same parameter/storage budget;
- compare bounded local attention against the existing streaming encoder;
- reject any design that improves short clips but breaks cache bounds, partial stability, timestamps, or sustained real-time performance.

## Phase 5: first integrations

Before deployment promotion, optionally run [ASR-COMP-01](../docs/PARAKEET_REDUX_COMPRESSION_RESEARCH.md) after the baseline and INT8 measurements exist. Ternary training and packed execution are experiments, not prerequisites for the first usable Tiny model. Keep streaming, noise, code-switch, names/numbers and confidence gates intact.

- Bolio local runtime adapter;
- LibreOffice dictation preview;
- text/Markdown export.

## Promotion gate

Tiny must process speech faster than real time on at least one declared local target, stay within its memory/package budget, and remain within the declared CER/WER gap from the offline baseline.
