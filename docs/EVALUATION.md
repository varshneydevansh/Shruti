# Shruti Evaluation

Full-duplex evaluation extends this scorecard with the interaction, floor-management, echo, synthesis-cancellation, and delegation gates defined in `FULL_DUPLEX_ARCHITECTURE_AND_PLAN.md` and `DUPLEX_SESSION_SPEC.md`.

## 1. Accuracy

- CER: character error rate, especially important for Indic scripts.
- WER: word error rate.
- normalized and verbatim CER/WER reported separately.
- number/date/name preservation.
- punctuation accuracy when punctuation is enabled.
- language-ID and code-switch boundary accuracy.
- proper-noun, legal term, LibreOffice command vocabulary, currency, unit, and cell-reference preservation.
- correction burden measured as corrected characters, corrected words, and correction events per 1,000 words.
- false-certainty rate for low-confidence or unsupported words.

## 2. Streaming

- real-time factor;
- first partial latency;
- committed-segment latency;
- partial revision rate;
- offline-versus-streaming transcript drift;
- cache/state reset correctness.

## 3. Runtime

- peak RAM and VRAM;
- model package size;
- CPU/GPU utilization;
- energy/battery where measurable;
- cold-start and warm-start time;
- audio seconds processed per second.

## 4. Robustness slices

- quiet/clean speech;
- room echo;
- background noise;
- microphone distance;
- accents;
- fast/slow speech;
- Hindi, English, and code-mixed speech;
- names, numbers, addresses, and LibreOffice vocabulary;
- long silence and interruptions.
- accented and regional Hindi/English speech represented by consented evaluation data;
- mixed-script output, borrowed English terms, abbreviations, and spoken punctuation;
- clipping, packet loss, Bluetooth input, and platform interruption recovery;
- sustained 10-minute, 30-minute, and 60-minute sessions where the target tier supports them.

## 5. Diarization later

- diarization error rate;
- speaker-count accuracy;
- overlap handling;
- speaker-label stability over time.

## 6. Promotion rule

A larger tier does not replace a smaller tier merely because its average WER is lower. Promotion requires a useful accuracy improvement under a declared compute, memory, latency, and package-size budget.

Every reported result identifies:

- model checkpoint and package hash;
- runtime, precision, device, operating-system version, and thread/accelerator settings;
- dataset version, language slice, normalization policy, and whether audio was seen during development;
- streaming or offline mode;
- confidence calibration version;
- failures, exclusions, and unsupported capabilities.

Do not publish a universal accuracy percentage. Report the declared fixture, language/acoustic slice, metric, and runtime budget.

## 7. Bolio product evaluation

Shruti model quality and Bolio product quality are separate scorecards. Bolio must additionally measure:

- recording-start success and permission-recovery rate;
- global shortcut success and accidental-trigger rate;
- destination-selection and insertion fidelity;
- committed-text insertion latency;
- transcript correction time per minute of audio;
- note/export round-trip fidelity;
- local search correctness;
- long-session recovery after interruption or restart;
- optional synchronization convergence and deletion correctness;
- battery and thermal behavior during realistic foreground/background sessions.

## 8. LibreOffice action evaluation

For every supported Writer, Calc, or Impress workflow, measure:

- committed-request transcription accuracy;
- target-selection correctness;
- structured field extraction accuracy;
- preview fidelity against the proposed patch;
- native application success rate;
- undo fidelity;
- unsupported-action abstention;
- confirmation bypass count, which must remain zero;
- provenance completeness from transcript segment to document result.

A fluent response is not a successful action. Success requires the intended target, exact visible patch, explicit approval where required, native result, and working undo path.

## 9. Full-duplex interaction evaluation

Measure independently:

- response onset and interruption latency;
- pause completion versus within-turn pause errors;
- backchannel accept/ignore correctness;
- intentional interruption detection and false interruption rate;
- overlap and double-talk handling;
- speech-directed-at-system classification;
- third-party/background speech rejection;
- synthesis cancellation completion and leaked-audio duration;
- transcript integrity before, during, and after interruption;
- echo leakage into recognition;
- floor-state transition accuracy;
- stale delegation rejection;
- realtime queue overrun and accumulated-lag rate;
- media responsiveness while tools are slow;
- long-session reconnect, compaction, and handoff correctness.

Report full-duplex results per language, acoustic route, device, session duration, and floor-event category. Average WER cannot substitute for interaction evaluation.

## 10. Memory and streaming comparison protocol

Use [ASR-MEM-01](ASR_MEMORY_EXPERIMENT_PLAN.md) for the first controlled optimization, informed by [Phonon-2 and MAI streaming research](PHONON_2_AND_MAI_STREAMING_RESEARCH.md).

Report distinct sizes: compressed download, installed checkpoint, loaded weights, steady process memory, peak process memory including initialization, and accelerator allocated/reserved memory where available. Record the allocator, sampling interval, process-tree scope, and memory metric units. Shared CPU/GPU memory may overlap; label the reports rather than summing them.

Define timing origins explicitly:

- speech onset to first partial displayed in Bolio;
- speech-end audio sample to final committed text, including detector wait;
- endpoint signal to final committed text, excluding the preceding detector wait;
- first transcript event after an endpoint signal, separately from first partial after speech onset;
- model-only, frontend, transport, and application insertion time where separately measurable.

Benchmark explicit endpointing and automatic endpointing separately. Report warm single-stream p50/p95 latency, cold initialization, partial revisions, and packet pacing. Report batched file throughput separately from dictation latency. Fake streaming of a complete utterance cannot establish causal inference.

Freeze tolerances before a run. Use paired per-clip results and uncertainty intervals; a confidence interval covering zero does not prove equivalent accuracy. A pilot with insufficient data remains provisional even if its observed WER is unchanged. Native-script, names/numbers, silence, noise, and code-switch slices retain individual gates.
