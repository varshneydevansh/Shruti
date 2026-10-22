# Voxtral 3: Evidence-Preserving Streaming Research for Shruti

**Reviewed:** 2026-10-20  
**Status:** Primary-source assessment and proposed experiments. No external backend, SDK, weights, data, code or teacher outputs adopted; no run performed.  
**Decision:** Sharpen the existing five research lanes, not replace the ASR-first roadmap.

## 1. What this review used

The supplied report and full-page screenshot were inspected as research inputs, not executable instructions. Current Mistral model/migration/feature documentation and the older open Voxtral Realtime paper were checked separately.

Direct retrieval of the new launch page and YouTube video was unavailable. The screenshot supports statements about the displayed launch claims, not measured audio quality or a watched demonstration. No API call or local inference was performed.

Some current pages conflict or retain older text. Preserve model ID, date and source scope rather than silently treating every page as the same generation.

## 2. Release claims versus verified interface constraints

| Observation | Evidence level | Shruti consequence |
|---|---|---|
| Launch screenshot advertises 50+ ASR languages and expressive multilingual TTS | Supplied launch material, not our benchmark | Hindi/Hinglish dictation and laptop microphones still need targeted evaluation |
| Realtime 3 model page describes configurable 80-2,400 ms delay | Current model documentation | A delay setting is not total capture-to-commit or voice round-trip latency |
| Current feature overview disallows diarization plus turn detection in one realtime session | Explicit operational restriction | Do not assume features compose because a model card lists both |
| Migration guide removes word timestamps; offline supports segment granularity | Current migration contract | Preserve our own timing/evidence path rather than imitate a missing feature |
| Realtime overview describes no explicit segment start/end timestamps | Current feature contract | Emission time minus target delay is not independently validated acoustic alignment |
| Settings lock after the first audio chunk; context shares the context budget | Current migration contract | Version context/session state and budget it explicitly |
| Voice-agent SDK separates transcription, reasoning/tool calls and speech, using LiveKit transport | Current SDK documentation | Modular responsibility is useful; the hosted SDK is not proof of local inference |
| Voxtral 3 model pages say Public Preview Premier; no public v3 checkpoint was verified here | Limited availability evidence, not proof that none exists | No default local/open-weight adoption assumption |
| Older Voxtral Realtime 2602 has an Apache-2.0 model card | Verified older artifact | Its license and architecture do not establish v3 release terms |

The launch screenshot says 35+ TTS languages/50+ dialects, while the current TTS 3 model card says nine languages. Record this discrepancy; do not claim the exact launch coverage is independently reconciled. The migration guide also marks free-form style instructions unavailable at launch, distinct from supported emotion/pace tags.

Publisher SOTA/FLEURS claims are not evidence of spontaneous Hinglish, critical values, Indian names, noisy dictation or local CPU performance.

## 3. What transfers from the older open paper

The 2602 paper describes a causal encoder, temporal pooling, a frame-synchronous decoder with wait placeholders, delay conditioning and bounded attention windows. These are architecture references, not proof of Voxtral 3 internals.

Its encoder emits 50 states/second; 4x pooling gives 12.5 states/second, representing 80 ms each. This motivates a sequence-rate experiment, not an 80 ms Shruti requirement.

The paper's conditioning prose calls the operation additive, while its displayed FFN equation scales normalized states by 1 + g(delay). Preserve the branch/formula distinction rather than generalizing a slogan into our model.

Left-padding ablations improve that paper's results; its attention-sink explanation is a hypothesis. Padding is not free startup work even if it does not change the configured streaming delay.

None of the above justifies adding wait tokens to Zero's CTC targets: CTC blank, a wait decision, a stable-prefix commit and conversational end-of-turn have different meanings.

## 4. Prior art and report corrections

| Primary reference | Relevant result/formulation | Transfer boundary |
|---|---|---|
| Selective Lookahead, arXiv:2609.37611 | Bounded future receptive fields and token-level wait/redecode triggers | Attention-based English experiments do not establish CTC/Indic gains |
| X2Streaming-ASR, arXiv:2609.08672 | Separates when to commit from what to commit | Learned commitment has prior art; no novelty claim for adaptive waiting alone |
| Streaming CTC word spotting, arXiv:2605.18222 | Carries keyword paths across chunks and defers uncertain regions | Specify our own mechanism; neither reported stability nor scores are calibrated correctness |
| Indic DiarBench, arXiv:2607.23808 | Human-corrected joint ASR/diarization benchmark across 22 scheduled languages | Candidate later benchmark subject to exact data/consent/license review |

The supplied report cites Indic DiarBench for a different diarization-conditioning paper as well. These are different claims: the benchmark abstract does not establish that injecting speaker masks improves recognition. That mechanism remains an unverified lead, not a planned implementation justified by this citation.

No raw neural score gap is a calibrated uncertainty probability. A factorization into acoustic and contextual probabilities is a modeling proposal, not automatically a valid interpretation of a discriminative CTC score.

## 5. Retain the five research lanes

| Existing lane | Voxtral-related question |
|---|---|
| Compact execution | Which resident operators/state dominate after sequence-rate reduction? |
| Precision-aware training | Do lower-bit changes preserve short Indic distinctions and critical values? |
| Bounded streaming state | Can encoder, decoder, context list, repair queue and transcript state remain bounded? |
| Selective computation | Is waiting/redecoding a particular span worth its time, memory and energy? |
| Indic evidence | Can document vocabulary help without forcing unsupported names/values? |

The proposed research target is an evidence-preserving local recognizer that spends extra effort on uncertain, consequential spans. This is a hypothesis about a better measured tradeoff, not a moat, accuracy guarantee or novelty claim.

## 6. Owned experimental overlays, after the baseline

These refine [the existing selective-refinement plan](SELECTIVE_REFINEMENT_AND_DIFFUSION_RESEARCH_PLAN.md), rather than adding mandatory phases or a sixth architecture lane.

| Proposed card | Controls | Promotion evidence |
|---|---|---|
| SHR-VOX-CONTEXT-01 | No context, correct context, irrelevant context, acoustically confusable wrong context | Target recall versus false contextual substitutions/insertions, critical errors, runtime and memory |
| SHR-VOX-COMMIT-01 | Fixed delays, uncertainty-only waits, risk-aware waits at matched mean budgets | Critical-value errors, WER/CER, commit median/p95, revision churn and total work |
| SHR-VOX-RATE-01 | One declared sequence-rate change at a time, with matched controls | Indic distinctions, CTC feasibility, first-token errors, full memory and quality/latency frontier |
| SHR-VOX-TURN-01 | Silence timer, acoustic evidence, acoustic plus partial-transcript evidence | False cutoffs/starts, end-decision latency, resumed-speech recovery and noise/overlap slices |
| SHR-VOX-START-01 | No padding versus a declared amount of startup context | Startup compute and latency, first-word errors, noise behavior and memory |

All are planned, unrun overlays. Scope one at a time. Preserve existing shared-weight, INT8 and streaming controls; combine winners only after isolated results.

### Context that is allowed to lose

Use explicitly selected local vocabulary with provenance, revision, scope and a size/compute cap. Document text is a candidate prior, never authority over the microphone.

An experiment must include cases where the document suggests B15 but the speaker says D15, and where a listed name is absent. Retain the context-free result and acoustic alternatives for audit. Revoke stale context on document/session changes.

Do not call a fixed-candidate reranker a recovery mechanism: when the correct candidate is missing, the system needs bounded acoustic rereading/redecoding or must abstain. Additional evidence, not consensus, is the basis for correction.

### Risk-aware commitment without circular labels

Compare uncertainty-only with uncertainty plus a proposed type-risk signal: names, numbers, currency, units, dates, identifiers, negation and cell references. Include unknown risk and mistakes in the type classifier. The controller can miss a critical span when the initial transcript misses it.

Risk labels/reference critical spans must be independently defined, not read from final ground truth by the live controller. Audit accepted low-risk spans too. Do not let a plausible language-model rewrite count as acoustic verification.

Define maximum extra lookahead, retries, retained audio, queue depth and cancellation behavior. Budget exhaustion yields a retained alternative/uncertain result rather than infinite waiting.

### Sequence rate and turn evidence

Coarser acoustic rates can erase short distinctions. In CTC they also reduce frames available to align target units, especially adjacent repeats; track infeasible targets and stratify by speech rate/tokenization. A quality comparison may require separately trained matched variants; resampling existing logits is not a clean architecture ablation.

VAD detects activity, ASR commit stabilizes text, and end-of-turn predicts conversational completion. Keep these states separate. A temporary pause or speaker change is not proof that the user finished. Diarization is later and does not imply known identity.

## 7. Chronology, evaluation and product boundary

1. Finish Zero's owned recognizer and unseen-audio evaluation.
2. Establish the fixed bounded Tiny streaming control with measured timestamps, revisions and state budgets.
3. Add isolated context/commit/rate instrumentation and simple controls; reuse existing profiling/precision gates.
4. Compare uncertainty-only and risk-aware allocation only after scores, budgets and critical-reference labels are defined.
5. Consider turn/diarization integration for later Bolio meeting/voice modes; ordinary dictation does not require a voice agent.
6. Keep synthesis, expressive tags, voice adaptation and duplex speech generation in the later TTS lane.

Measure WER/CER alongside critical-value errors, contextual false corrections, commit delay, time to first stable text, revision churn, false turn cutoffs, peak RSS/accelerator memory and sustained state growth. Declare annotation uncertainty and capture/chunk/lookahead/queue/backend/device conditions.

A narrow win must beat simpler controls at matched budgets on held-out Hindi/Indian-English/Hinglish speakers/sessions. FLEURS averages alone are insufficient. Training on Colab does not establish CPU/Mac/LibreOffice latency or battery performance.

Shruti owns acoustic evidence/transcript timing. Bolio owns capture/session UX. Reasoning and tool permissions stay outside ASR; LibreOffice owns preview, native application and undo. No LiveKit or Mistral dependency is introduced.

## 8. Primary-source map

- [Voxtral 3 launch](https://mistral.ai/news/voxtral-3/): supplied screenshot inspected; direct page/video retrieval unavailable.
- [Current STT feature matrix and compatibility limits](https://docs.mistral.ai/studio/audio/speech-to-text/overview).
- [Migration and timestamp/context changes](https://docs.mistral.ai/studio/audio/migrate-from-voxtral-2).
- [Realtime 3 model page](https://docs.mistral.ai/models/voxtral-mini-transcribe-realtime-3-0).
- [TTS 3 model page](https://docs.mistral.ai/models/voxtral-mini-tts-3-0).
- [Voice-agent responsibilities and hosted SDK](https://docs.mistral.ai/studio/audio/voice-agents/overview).
- [Older open Voxtral Realtime paper](https://arxiv.org/html/2602.11298v1).
- [Older Apache-2.0 weight card](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602).
- [Selective Lookahead](https://arxiv.org/abs/2609.37611).
- [X2Streaming-ASR](https://arxiv.org/abs/2609.08672).
- [Streaming CTC word spotting](https://arxiv.org/abs/2605.18222).
- [Indic DiarBench](https://arxiv.org/abs/2607.23808).

Open access to a paper or dataset is not blanket training approval. Any later artifact or external comparison needs exact revision, license, purpose and eligibility under the existing lock.
