# Shruti Architecture

For continuous listening, barge-in, simultaneous capture/playback, and asynchronous reasoning/tool delegation, see:

- `FULL_DUPLEX_ARCHITECTURE_AND_PLAN.md`
- `DUPLEX_SESSION_SPEC.md`
- `FULL_DUPLEX_RESEARCH_REFERENCE_MAP.md`

## 1. Scope

Shruti begins as a speech-to-text system. TTS, diarization, meeting summaries, and application UX remain separate modules around the recognizer.

Shruti does not interpret application intent or edit documents. Those responsibilities remain outside the recognizer:

```text
Shruti       -> acoustic evidence, transcript state, timestamps, confidence
Bolio        -> recording/session/note UX and application request envelopes
aKriti       -> source-grounded document understanding
Kriti        -> bounded reasoning and proposed actions
LibreOffice  -> patch validation, preview, native application, and undo
```

This separation allows the speech model, product clients, document intelligence, and action planner to improve independently without changing the meaning of committed speech.

## 2. End-to-end flow

~~~text
audio source
  -> capture/decode
  -> sample-rate/channel normalization
  -> optional denoise and automatic gain control
  -> voice activity detection
  -> segmentation
  -> log-Mel frontend
  -> acoustic encoder
  -> CTC or later transducer/decoder head
  -> token/grapheme decoding
  -> timestamps and confidence
  -> text normalization
  -> ShrutiTranscript
~~~

## 3. Why these components exist

| Component | Concept | Why Shruti needs it |
|---|---|---|
| PCM waveform | discrete sampling, amplitude, bit depth | canonical numerical audio input |
| resampling | Nyquist theorem, anti-alias filtering | make recordings comparable at 16 kHz initially |
| framing | local stationarity | speech characteristics are useful over short windows |
| Hann window | spectral leakage | reduce frame-boundary artifacts before FFT |
| FFT/STFT | Fourier analysis | convert time-domain sound into evolving frequency content |
| Mel filterbank | perceptual frequency scaling | concentrate representation where speech distinctions matter |
| logarithm | decibels/dynamic range | compress large energy differences |
| SpecAugment | regularization and invariance | improve robustness to missing bands/time regions |
| convolution | local patterns and downsampling | capture nearby acoustic structure and shorten sequences |
| recurrent/attention encoder | sequence modeling | combine phonetic evidence over time |
| CTC | latent alignment and dynamic programming | train from utterance transcript without word timestamps |
| decoder | search and probability | turn frame/token probabilities into text |
| confidence | calibration | expose uncertain text to applications and users |

## 4. Recognition heads

### CTC first

CTC is the first implementation because it makes alignment explicit, supports efficient inference, and is realistic on limited compute.

### Transducer later

RNN-T or a related streaming transducer may be evaluated for Tiny/Small after the CTC baseline is reproducible.

### Autoregressive decoder later

An autoregressive decoder may improve contextual text generation but adds latency, KV state, beam-search complexity, and hallucination risk. It is not required for Zero.

## 5. Language representation

Initial outputs must preserve Unicode native scripts. The tokenizer decision is benchmarked per tier:

- Unicode graphemes or characters for Zero;
- grapheme-aware subwords for Tiny/Small if compression improves without harming Indic text;
- byte fallback for unseen symbols and mixed scripts;
- punctuation and inverse text normalization as derived steps, not silent source replacement.

## 6. Streaming contract

Tiny and above process bounded chunks:

~~~text
audio chunk
  + bounded left context/cache
  -> partial transcript
  -> stability policy
  -> committed transcript segment
~~~

A partial token is not final text. Applications must distinguish provisional and committed segments.

A committed segment is append-oriented, but it may later receive a separate human-correction event. Corrections never rewrite acoustic model history. Every consumer can therefore distinguish:

- what Shruti originally committed;
- what normalization produced;
- what a human corrected;
- what text an application ultimately inserted or acted upon.

## 7. Separate speaker pipeline

Speaker diarization answers who spoke when. ASR answers what was spoken. They exchange timestamps but remain separate evaluable modules:

~~~text
audio -> diarization segments
audio -> ASR segments
        -> timestamp alignment
        -> speaker-tagged ShrutiTranscript
~~~

## 8. General multimodal-model research boundary

Shruti remains a dedicated streaming speech recognizer. General image/audio/text models may provide open-weight comparison checkpoints or architecture hypotheses, but they do not redefine the core ASR path.

Owned hypotheses worth testing later:

- lightweight audio projection versus a dedicated acoustic encoder;
- per-layer embedding capacity for compact local models;
- hybrid bounded-window/global attention for long recordings;
- sparse expert activation after dense baselines are stable;
- explicit abstention and calibrated uncertainty;
- optional text-language reasoning after committed acoustic transcription.

Required separation:

```text
streaming acoustic evidence -> Shruti ASR -> committed ShrutiTranscript
                                              |
                                              +-> optional text reasoning/notes
```

A general multimodal decoder must not silently replace acoustic evidence, timestamps, partial/committed state, or uncertainty with fluent generated text.

## 9. Product integration rule

Shruti exposes `ShrutiTranscript` events and capability metadata through `SpeechRuntime`. It does not expose internal decoder tensors or model-specific token streams as application contracts.

Bolio may transform committed speech into a request envelope, but downstream actions must reference the committed segment IDs that caused the request. Consequential actions require an application-specific preview and confirmation gate. Fluent intent inference must never be treated as evidence that uncertain speech was recognized correctly.
