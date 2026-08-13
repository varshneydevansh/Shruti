# Shruti Core Specification

## Target

- provisional 300M-800M parameters;
- workstation/on-premise;
- long-form and hard acoustic conditions;
- multilingual support only where evaluated.

## Architecture

Architecture remains experiment-driven. Candidates may include larger Conformer, transducer, or encoder-decoder systems. No architecture is adopted because of model branding alone.

## Training

- likely requires cloud/workstation compute beyond RTX 2060;
- open-weight initialization allowed only through the lineage policy;
- adapters and distributed training are optional tools, not ownership claims;
- all checkpoints must be reproducible from manifests.

## Runtime

- PyTorch research;
- optimized CUDA/TensorRT or ONNX path;
- bounded-memory long-form processing;
- explicit throughput/latency modes;
- no hidden cloud requirement.

## Safety

- uncertain names/numbers remain marked;
- speaker diarization is a separate confidence-bearing module;
- domain context may bias decoding but cannot silently rewrite verbatim evidence;
- recording and training consent remain explicit.

