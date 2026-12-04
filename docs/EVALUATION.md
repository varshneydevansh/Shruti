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

## 11. Candidate Recovery, Gate Audits and Execution Provenance, 2026-10-20

Plans: [Selective Refinement and Diffusion](SELECTIVE_REFINEMENT_AND_DIFFUSION_RESEARCH_PLAN.md), [Resumable Colab Experiments](COLAB_RESUMABLE_EXPERIMENT_WORKFLOW.md). The new cards are planned and unrun.

| Measurement | Definition or required distinction |
|---|---|
| Candidate coverage | Fraction of independently labelled evaluable words/critical spans whose correct reading is present in the declared first-pass candidate set; report normalization and candidate budget |
| Oracle candidate result | Labelled diagnostic upper bound, not an automatic selection policy or product accuracy |
| Gate recall and cheap-path misses | Errors escalated versus all known errors, plus errors in non-escalated items; audit confidently wrong cases, not only low scores |
| Accepted critical-error risk | Wrong names/numbers/units among automatically accepted evaluable critical items at a declared coverage; state denominators, slices and intervals |
| Repair harm | Previously correct readings changed incorrectly, unsupported insertions/deletions and altered normalized meanings |
| Unavailable evidence | Expired/withheld source windows, unsupported script and unreadable/inaudible cases; report exclusions and abstentions explicitly |
| Total selective cost | First pass, gate, source buffering/I/O, cold loads, reread/refinement, alignment, cache/replay and application insertion |

Report read versus spontaneous speech, Hindi/English/Hinglish, accents, microphones, silence/noise, chunk boundaries and names/numbers separately. Speaker/session/source groups and derived chunks must not cross train/calibration/test boundaries. Separate verbatim and normalized forms. Do not let document vocabulary or a reference transcript leak into the deployed context policy.

Compare no extra pass, fixed beam/reranking, bounded owned acoustic reread, fixed shared-depth refinement and optional masked/diffusion refinement under declared budgets. Different models or pretraining data are disclosed factors, not decoder-only gains. Intermediate CTC supervision and repeated shared-block agreement do not certify safe exits.

Streaming equivalence compares incremental and batch execution under the same context/normalization rules. Report right-lookahead wait, partial churn, finalization, p95 stalls and sustained state growth. Passing offline audio through chunk-shaped calls is not sufficient causal evidence.

For Colab record code/config/data/environment/checkpoint hashes, complete-generation eligibility, restored sample/update positions and continuation mode. Interruption tests, incomplete-publication fallback and cross-hardware continuation are separate planned recovery checks, not implied by loading weights. Keep cumulative resource use even when rolling back. Report cloud training metrics separately from local deployment measurements.

## 12. Owned Alignment, Voxtral-Inspired Streaming and Later TTS, 2026-10-20

Status: planned and unrun. [Alignment](CTC_FORCED_ALIGNMENT_PLAN.md), [Voxtral research](VOXTRAL_3_STREAMING_RESEARCH.md) and [Pocket/Gradium research](POCKET_TTS_AND_GRADIUM_PHONON_RESEARCH.md) add controls, not performance claims.

| Area | Required controls and evidence |
|---|---|
| CTC mechanics | Independently constructed paths, blank/repeat topology, deterministic ties, empty/invalid inputs, non-finite failures and sample-coordinate fixtures |
| Real alignment | Independently supplied/reviewed text and timing references; median/p95 boundary error, coverage, critical-word errors and mismatched-text false acceptance |
| Alignment provenance | Speaker/session/recording-grouped splits; cache invalidation; all derived crops/revisions stay grouped; review and training eligibility remain distinct |
| Context biasing | No, correct, irrelevant and acoustically confusable wrong context; target recall and false contextual substitution/insertion rates |
| Commitment | Fixed-delay, uncertainty-only and risk-aware policies at matched mean compute/latency; commit median/p95, revisions, critical errors and timeout behavior |
| Sequence rate | Short Indic distinctions, speech-rate slices and CTC infeasibility from fewer frames; account for any separately trained matched controls |
| Turn evidence | Silence timer versus acoustic versus acoustic-plus-text; false cutoffs/starts, temporary pauses, resumed speech, noise and overlap |
| Sustained execution | Complete RSS/accelerator peaks and state growth, queue bounds, retained audio, threads/backend/device and cold/warm/startup costs |
| Later synthesis | Exact content, independent listening, EOS/omissions/repetition, names/numbers/units, first audio, RTF, complete memory and playback cancellation |

High alignment scores or same-model greedy agreement are not independent content verification. Include wrong-but-feasible transcripts and audit accepted cases. Keep ambiguous/unavailable timing visible rather than dropping failures from boundary statistics.

Risk labels and critical reference spans must be independent of the live controller. The controller cannot inspect final ground truth and may misclassify or miss a critical word; measure those failures. Raw neural margins are uncalibrated signals until evaluated. Preserve Hindi/Indian-English/Hinglish code switching and separately score script/rendering policy.

Do not infer acoustic word boundaries by simply subtracting a configured delay from emission time. Do not infer local latency from hosted API settings, Colab throughput, a FLEURS average or an offline known-text alignment.

For TTS, automatic ASR WER is an intelligibility diagnostic, not ASR model accuracy, naturalness proof or a source of training transcripts. Use separately labeled pronunciation/meaning fixtures and independent listening; sharing one normalizer between expected and produced forms can conceal errors.

All new cards require predeclared fit/calibration/final partitions, budgets, failure slices, source lineage and promotion criteria. No benchmark, training, deployment or recovery validation was executed for this update.

## 13. Typed Decisions and Meaning Preservation, 2026-10-22

Plans: [shared contract](SHARED_DECISION_CONTRACT_V0.md), [dictation research](LOCAL_DICTATION_AND_TYPED_DECISION_RESEARCH.md). SHR-DEC-CONTRACT-01, SHR-DEC-CAL-01 and SHR-JEV-EXP-01 are planned and unrun; reuse existing evidence/gate/repair baselines.

- Selective error = wrong automatically accepted evaluable items / accepted evaluable items. Coverage = accepted / all eligible evaluable items. No acceptance gives undefined error, not perfection.
- Report critical subsets, counts/exclusions/intervals, correction/review burden and both wrong-high-confidence/all-items and wrong/high-confidence-items.
- Distinguish raw/normalized scores from scoped calibrated probabilities. Brier/ECE do not establish sufficient evidence or individual truth.
- Stress missing/expired/inaudible audio, contradictory vocabulary, omitted correct candidates, option order/distractors/paraphrases, precision/language/microphone shift and ordinal use if applicable.
- Keep causal labels free of unavailable future evidence; separate fit/calibration/sealed test and group related recordings, speakers/sessions and derived chunks.
- Compare cheap-only, always-extra and selective controls with beam/features/head/criticality/replay/loading costs. Audit confident non-escalated mistakes and the criticality detector's own misses.
- Score literal recognition, typed interpretation, formatting, explicit rewriting and inserted/action-used text separately, with source links and stage-local harm.
- Separate preview, native causal partials, streamed upload and final file recognition. Protocol partial events and fast batch RTF do not prove streaming.
- Record artifact/resident/activation/scratch/state/queue and startup peaks; cached-state timing is not fresh-audio latency. Do not double-count shared memory.
- Bolio needs focus/destination safety, cancellation, single insertion, permissions, recovery, deletion/privacy and actual LibreOffice application/undo evidence.

Shruti-Hard-HI-EN is a proposed eligible human-labelled real benchmark, not a released dataset. Small pilots test mechanics. Percentage/ECE/near-zero-error targets are provisional; no universal accuracy, risk guarantee, moat or device support is established.

## 14. Memory Lifetime and Evidence Retention, 2026-10-23

Plan: [Memory Lifetime and Packed Execution](HATCHZIP_INSPIRED_MEMORY_LIFETIME_RESEARCH.md). ASR-MEM-02, SHR-LIFE-PACK-01 and SHR-LIFE-REPAIR-01 are planned and unrun; keep a fixed causal streaming reference for live claims.

| Treatment | Required isolated comparison |
|---|---|
| Buffer reuse | Same checkpoint/precision/context/decoder; frame/emission parity within declared tolerances, transcript and reset behavior, startup/steady memory and p95 latency |
| Packed execution | Same quantized weights/scales/shapes; expansion, operator precision, scratch/lookup cost and complete recognition/time/memory results |
| Retention policy | Same reader/gate/repair; evidence horizons, lost correction opportunities, false corrections, expired/unavailable states and non-escalated critical errors |

Include chunk-boundary phonemes, later disambiguation, numbers/names, Hindi/English/Hinglish switches, silence/noise, overload, cancellation and session reset. Reference labels cannot be visible to the online policy. Cached or committed text is not independently verified acoustic truth.

Measure peak simultaneous live allocations and actual process/accelerator scopes without double-counting shared memory. Record queue/retention/rebuild costs, initialization peaks and sampler limitations. Allocator-reserved memory may outlive tensor references; a smaller live-tensor estimate alone is not lower RSS.

Keep inference eviction, requested recording storage, durable capture recovery and complete training resume separate. Missing source must not silently trigger recording extension, cloud fallback or fabricated correction. A claimed memory win requires predeclared accuracy/critical-error/latency margins and a second independent acoustic slice; no experiment or safety guarantee is delivered by these cases.


## 15. Public Hindi Anchors and Script-Agnostic Scoring, 2026-11-05

Planned, not run. From `BLUEPRINT_2026_11.md`.

**Public anchors:**
- Hugging Face Open ASR Leaderboard, Hindi track (Monsoon test set, OIWER via `pip install voi_oiwer`)
- MUCS 2021 Hindi-English
- Vaani
- IndicVoices
- FLEURS-hi

Report baselines at the **latency actually used**. Example: Nemotron-3.5 streaming is 6.8 WER at 1.12 s chunks but 8–11 at dictation latency.

**Script-agnostic metrics:**
- OIWER
- SN-WER (arXiv 2606.02548)

These sit beside verbatim CER/WER so that Devanagari vs Roman rendering choices are not scored as recognition errors.

**Renderer metrics:**
- per-word script agreement with the user's choice;
- corrections needed per 100 words;
- generalisation of one correction to unseen words (simulated users on Dakshina);
- script flicker rate during streaming.

**Schwa:** deletion accuracy on held-out Hindi words (reference: ~98% in Arora 2020).

**Lattice privacy:**
- Train a speaker-ID attacker on transcript, pruned lattice and posteriors.
- The lattice passes only within 5 points of the transcript-only attack.

**Quantisation:** Hindi vs English WER delta under int4. Kill uniform int4 if Hindi degrades more than 2× English.
