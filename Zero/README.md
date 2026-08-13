# Shruti Zero

Shruti Zero is the from-scratch learning recognizer. Its job is to make every important ASR step understandable and executable on the RTX 2060.

It is not a production model and makes no broad multilingual claim.

## Outcome

~~~text
short 16 kHz mono utterance
  -> log-Mel features
  -> small encoder
  -> CTC probabilities
  -> decoded Unicode text
  -> CER/WER
~~~

## Core concepts

PCM, sampling, Nyquist, FFT, STFT, windowing, Mel filters, log energy, normalization, convolution, recurrent sequence modeling, CTC, edit distance, autograd, optimization, batching, padding, mixed precision, checkpoints, and reproducibility.

