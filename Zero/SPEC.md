# Shruti Zero Specification

## Inputs

- WAV/PCM initially;
- mono;
- 16 kHz;
- short utterances;
- one initial language or deliberately bounded language pair.

## Architecture target

- 5M-20M parameters;
- owned log-Mel frontend;
- convolutional subsampling;
- BiGRU or small Conformer encoder;
- CTC head;
- greedy decoding.

## Training target

- runs on RTX 2060 6GB;
- full training state is resumable;
- no open-weight initialization;
- no external speech model as product backend.

## Outputs

- Unicode transcript;
- token/frame scores;
- processing timings;
- model/checkpoint provenance;
- CER/WER report.

## Promotion

Zero is complete when the entire pipeline is understood, tested on fixtures, and reproducible. Accuracy need not be commercially competitive.

