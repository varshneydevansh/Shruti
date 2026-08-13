# Shruti Small Specification

## Target

- 80M-250M parameters;
- multilingual native-script output;
- robust offline transcription and optional streaming;
- desktop/local deployment.

## Initialization

Either:

- from-scratch Shruti training; or
- a declared license-compatible open-weight initialization with complete lineage.

The two must be named distinctly in manifests.

## Required capabilities

- timestamps;
- calibrated segment confidence;
- language/script tags;
- alternatives for uncertain spans;
- number/name preservation checks;
- ShrutiTranscript output.

## Runtime

PyTorch, ONNX Runtime, CUDA/TensorRT candidate, and Apple runtime candidate. CPU support is measured, not assumed.

