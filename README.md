# Shruti

Shruti is a local-first speech-to-text model family, runtime, and learning project.

The first objective is speech recognition. Text-to-speech, speaker diarization, meeting intelligence, and voice-driven actions are separate later capability lanes.

Shruti is not an application wrapper around a hosted speech API. License-compatible open weights may be evaluated or used as declared initialization material, but the project owns its data contracts, training code, model changes, evaluation, runtime interfaces, and product behavior.

## Model family

| Tier | Purpose | Initial scale | Primary runtime |
|---|---|---:|---|
| Shruti Zero | Learn and implement the full ASR path from scratch | 5M-20M parameters | RTX 2060 research |
| Shruti Tiny | Streaming local dictation and commands | 15M-50M parameters | laptop CPU/GPU, later mobile |
| Shruti Small | High-quality multilingual local transcription | 80M-250M parameters | desktop GPU, Apple Silicon, capable CPU |
| Shruti Core | Robust long-form and domain-adapted transcription | 300M-800M parameters | workstation/on-premise |

Parameter ranges are planning targets, not product claims. A tier is promoted only after it passes its evaluation and runtime gates.

## North star

~~~text
audio
  -> owned preprocessing
  -> owned Shruti model
  -> timestamped ShrutiTranscript
  -> local applications and integrations
~~~

The first concrete milestone is:

~~~text
one audio clip
  -> waveform and spectrogram
  -> Shruti Zero
  -> text
  -> CER/WER report
  -> reproducible checkpoint and model card
~~~

## Repository layout

~~~text
Shruti/
  Zero/       train the first recognizer from scratch
  Tiny/       streaming and device-efficient recognizer
  Small/      multilingual and code-mixed local recognizer
  Core/       high-quality workstation recognizer
  docs/       shared architecture, learning, evaluation, runtime, and product plans
~~~

Each model tier has:

- README.md: role and boundaries.
- PLAN.md: chronological phases and learning objectives.
- SPEC.md: input, output, architecture, runtime, and promotion requirements.

## Shared architecture

~~~text
capture or audio file
  -> decode/resample to mono PCM
  -> voice activity detection and segmentation
  -> log-Mel feature extraction
  -> acoustic encoder
  -> recognition head
  -> token/grapheme decoding
  -> timestamp/confidence generation
  -> ShrutiTranscript
~~~

Read:

- docs/ARCHITECTURE.md
- docs/LEARNING_MAP.md
- docs/TRANSCRIPT_SPEC.md
- docs/EVALUATION.md
- docs/RUNTIME_SYSTEMS_PLAN.md
- docs/MULTIMODAL_OPEN_WEIGHT_RESEARCH_PLAN.md
- docs/OWNERSHIP_AND_LICENSING.md
- docs/BOLIO_PRODUCT_LANE.md
- docs/BOLIO_CROSS_DEVICE_PLAN.md

## Project principles

- Build-first learning: every concept must connect to a runnable experiment.
- Local-first: recordings and transcripts stay on the user device by default.
- Native-script fidelity: Hindi and other Indic languages are not silently romanized.
- Explicit uncertainty: unstable words, speakers, and timestamps remain reviewable.
- Reproducibility: datasets, checkpoints, runtimes, precision, and metrics are recorded.
- Small before large: Zero must work before Tiny; Tiny before Small; Small before Core.
- Honest ownership: inherited weights, code, and data are disclosed in model manifests.
- Visible recording: no stealth capture or hidden meeting bot behavior.

## Product lanes

Shruti is the model and runtime family. Products consume Shruti without redefining it.

- Bolio: cross-device local voice workspace for desktop, mobile, web/browser, and LibreOffice.
- LibreOffice: dictation, imported-recording transcription, and read-aloud later.
- Bolio meeting mode: local recording, transcription, diarization, and structured notes later.
- aKriti/Kriti bridge: transcripts may enter document workflows through an explicit adapter.

## License

Project code and documentation are licensed under Apache License 2.0. Model weights and datasets are not automatically covered by the code license. See docs/OWNERSHIP_AND_LICENSING.md.
