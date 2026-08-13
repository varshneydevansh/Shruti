# Shruti Small Chronological Plan

## Phase 1: multilingual data and evals

- language-by-language manifests;
- speaker-safe train/dev/test splits;
- native-script and code-mixed fixtures;
- per-language CER/WER dashboard.

## Phase 2: architecture scaling

- scale encoder width/depth under a fixed runtime target;
- compare CTC and streaming transducer only through controlled experiments;
- evaluate grapheme versus subword targets.
- compare dedicated acoustic encoding with lightweight audio projection under identical multilingual fixtures;
- evaluate hybrid bounded-window/global attention only if long-recording failures justify it;
- keep sparse expert routing out until a dense Small baseline is profiled and reproducible.

## Phase 3: robustness

- noise, reverberation, microphone, accent, speed perturbation;
- names, numbers, addresses, and office vocabulary;
- calibrated confidence and alternatives.

## Phase 4: adaptation and compression

- license-clean initialization experiment if justified;
- compare any general multimodal open-weight candidate only on short-audio reference slices; do not promote it without streaming, timestamp, confidence, and long-session gates;
- adapters/domain tuning;
- distillation into Tiny;
- INT8 and runtime parity.

## Phase 5: product readiness

- long recording transcription;
- LibreOffice and Bolio integration;
- correction capture with consent;
- model package and failure documentation.

## Promotion gate

Every supported language must have held-out metrics and confidence calibration. “Multilingual” is not a single average score.
