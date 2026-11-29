# Selective Refinement, Shared Depth and Diffusion Research

**Recorded:** 2026-10-20  
**Status:** Corrected research queue; all new cards are planned and unrun. No model, decoder, routing policy or device capability is selected.  
**Compute:** [Local and resumable Colab workflow](COLAB_RESUMABLE_EXPERIMENT_WORKFLOW.md).

## 1. Current ordering

~~~text
Zero: PCM -> FFT/STFT/log-Mel -> tensors/autograd -> owned CTC
    -> tiny-set overfit demonstration
    -> independent unseen-audio evaluation
Tiny: fixed-depth bounded streaming and transcript-state baseline
    -> fixed shared-weight / intermediate-CTC comparisons
    -> floating-point profile and isolated INT8 experiment
    -> bounded selective span refinement
    -> optional adaptive-depth, diffusion or lower-bit execution experiments
~~~

Small offline architecture exercises may run earlier for learning when separately authorized. They cannot be promoted as streaming product improvements. Diffusion and extreme quantization are optional branches selected by measured bottlenecks, not mandatory stages that delay usable dictation.

The five lanes remain compact execution, precision-aware training, bounded state, selective compute and Indic fidelity. Keep TTS, diarization, full-duplex conversation and Bolio application intelligence in their existing later lanes. Parameter ranges remain planning targets; an optional sub-million-parameter control does not redefine Zero/Tiny/Small/Core.

## 2. The baseline must really stream

Use bounded feature windows, declared left context/right lookahead, normalization that does not inspect future utterance statistics, cache/reset behavior and an explicit partial/commit/correction policy. Fast transcription of a completed recording is not causal streaming.

Compare incremental execution against a batch reference using the same causal/chunk-context policy. Do not demand equivalence to an unrelated unrestricted bidirectional model or hide right-context wait outside the latency measurement.

Measure speech-onset to first useful partial, partial churn, stable-commit delay, speech-end finalization including endpoint wait, chunk p50/p95, cumulative lag, silence/noise false text and long-session memory. A compute exit is not a commit; a committed segment is stable application state, not certified acoustic truth. Later corrections remain attributable events under the existing transcript contract.

The initial baseline uses a fixed architecture/depth. Adaptive chunk depth needs a separate cache/state transition contract; shallow chunks cannot silently leave deeper future caches missing or stale.

## 3. Aurora control: specify the actual topology

The released Aurora implementation reuses each unique block consecutively, with separate normalization parameters for its applications:

~~~text
B1(pass 1) -> B1(pass 2) -> B2(pass 1) -> B2(pass 2)
           -> B3(pass 1) -> B3(pass 2) -> B4(pass 1) -> B4(pass 2)
~~~

It is not two traversals of B1 -> B2 -> B3 -> B4. Test that different traversal separately if there is a hypothesis for it.

Compare an owned eight-distinct-block control, a four-block/two-application condition and the latter plus intermediate CTC. Hold data, frontend, logical depth, width, optimizer policy and declared update budget fixed where appropriate; measure actual compute rather than assuming identical FLOPs. A matched-parameter comparison and a matched-time comparison are separate controls.

Weight reuse reduces unique parameters, not automatically arithmetic, training activations, export size or per-depth streaming state. Intermediate CTC is supervision, not a validated uncertainty estimator or safe early exit. Repeated agreement from the same shared representation is not independent voting.

Aurora's INT8 implementation dequantizes linear weights for floating-point operations. Its benchmark file reports INT8 accuracy and runtime separately; checkpoint size, arithmetic precision and measured speed must not be collapsed into one headline. Its English results and full training schedule are not Indic or Colab reproduction promises.

## 4. Tokenization and Indic evaluation corrections

CTC produces predictions over subsampled feature frames. Changing output units can change vocabulary/projection cost, alignment feasibility and beam work; it does not automatically reduce acoustic encoder steps. BBPE16's non-Latin results justify a controlled representation comparison, not an assumed Hindi CTC speedup.

Compare declared code-point, composite/grapheme-aware, subword or fallback schemes only with fixed data/capacity and explicit Unicode handling. Test unseen names, native-script output, code switches, repeated labels, numbers and normalization separately. Do not choose a large vocabulary solely because its transcript token count is lower.

Build speaker/session-separated real Hindi/English/Hinglish slices: read versus spontaneous speech, Indian names/places, numbers/units, fan/keyboard/echo, multiple microphones, restarts/fillers, chunk-boundary words and silence/non-speech. Keep verbatim recognition distinct from optional display normalization.

Vividh-ASR supports condition-stratified evaluation, not a universal hard-first training recipe. Its Hindi results favor a single-stage high-learning-rate condition over its reverse curriculum overall; those are Whisper adaptation findings, not proof about a from-scratch CTC model. Curriculum and schedule changes need their own ablation.

## 5. Acoustic-evidence-constrained selective refinement

~~~text
small fixed streaming recognizer
    -> provisional readings + acoustic/source intervals
    -> cheap declared gate
          +-> no escalation: retain baseline result / permitted commit policy
          +-> uncertain: bounded source window and candidate refinement
          +-> insufficient evidence or exhausted budget: alternatives / review
~~~

Use deterministic disagreement, critical-content and source-quality reasons before assuming a new neural gate is necessary. Preserve scores, their semantics, model/calibration identity, audio interval, original candidate state and correction history. Confidence features, thresholds and number of passes remain experimental settings.

**Candidate coverage is a prerequisite.** If the correct word is absent from first-pass candidates, reranking them cannot recover it. Measure oracle candidate coverage and allow a separately evaluated bounded acoustic reread to propose new candidates. Use enough neighboring audio to avoid clipping phonemes; insertion/deletion and changed token counts must preserve interval and revision mappings.

**Audit the cheap path.** Independently inspect non-escalated cases, including confidently wrong silence, names, numbers and switches. Report residual errors among accepted/non-escalated items, gate recall, false corrections, review rate and total cost. Use disjoint grouped fitting/calibration/test data; raw confidence or repeated agreement is not calibrated correctness.

**Bound retention and work.** Declare source-buffer horizon, lookahead, crop/window duration, retries, maximum model residency and deadlines. Cache/replay, gate, cold loading and evidence storage all count. If audio has expired or permission is absent, abstain rather than fabricate or record indefinitely.

## 6. Diffusion is one optional repair condition

After a fixed streaming and simpler selective baseline exists, compare:

| Condition | Isolated question |
|---|---|
| No extra pass | What errors and cost does the ordinary baseline have? |
| CTC beam or fixed contextual reranking | Does a simpler decoder resolve the disputed span? |
| One stronger owned acoustic reread | Does additional source-conditioned capacity help? |
| Fixed shared-depth refinement | Does reusing owned weights help at useful execution cost? |
| Masked/diffusion refinement | Does parallel iterative repair justify its model, steps, memory and latency? |

Do not call a larger refiner a decoder-only improvement. Declare all model/data/initialization differences and keep language context from overriding unsupported acoustic evidence. Compare full quality/resource tables, not only a gain-per-cost ratio. Any adaptive exit also requires state correctness and false-exit evaluation.

dLLM-ASR uses an 8B diffusion language model and a large speech encoder; its 4.44x speed comparison is against large autoregressive LLM-ASR, not tiny CPU CTC. MDM-ASR starts from a roughly 1B model and reports A100 inference; its table includes faster CTC baselines alongside accuracy differences. Neither establishes local CPU or Hindi/Hinglish improvement for Shruti.

Mercury 3 is a hosted text-model research reference, not a selected acoustic model. Its vendor GPU token throughput and voice-response integrations do not establish ASR. No Mercury API, external ASR pipeline, diffusion checkpoint or teacher output is adopted.

## 7. Controlled cards and promotion gates

| Card | Prerequisite and one question | Required evidence |
|---|---|---|
| SHR-STREAM-BASE-01 | Zero unseen-audio control; establish fixed bounded streaming | Declared causal context, reset/equivalence behavior, latency, revision and long-session state measurements |
| SHR-AURORA-CTRL-01 | Fixed streaming control for product claims; compare distinct versus consecutively shared blocks | Critical-token/WER/CER, unique/exported bytes, logical work, real memory, cache and p95 latency |
| SHR-INTERCTC-01 | Freeze the selected control; add only intermediate supervision | Repeated-seed results within budget and unchanged streaming/normalization contract; no automatic exit promotion |
| SHR-REPAIR-01 | Freeze first-pass and available refinement controls; vary one bounded gate/recovery policy | Candidate coverage, non-escalated errors, new errors, accepted risk/coverage and all added execution/storage cost |
| SHR-DIFF-01 | Streaming and simpler repair controls; test one declared masked/diffusion condition | Critical errors, source-grounded edits, steps, cold/resident memory and latency at a matched declared budget |
| SHR-COLAB-RESUME-01 | Tiny owned loop; interruption and publication controls | Complete-state recovery, sample/update accounting, fallback and explicitly labelled hardware-change branches |

These extend, rather than replace, ASR-MEM-01 and the existing recursion/state/exit and Indic evidence cards. All are planned and unrun. Set authorization, data/sample, time, memory, storage and cost gates before execution; a documentation update grants none of them.

## 8. Primary reference map

Checked for the 2026-10-20 assessment; source results are not Shruti measurements.

- [Aurora model card](https://huggingface.co/AuroraAI-Research/AuroraASR-1M), [implementation](https://huggingface.co/AuroraAI-Research/AuroraASR-1M/blob/main/modeling_auroraasr.py), and [benchmark file](https://huggingface.co/AuroraAI-Research/AuroraASR-1M/blob/main/benchmark_results.json): small shared-weight CTC reference, not an adopted recognizer or quality target.
- [Intermediate CTC, 2102.03216](https://arxiv.org/abs/2102.03216): auxiliary supervision precedent; safe exits are a separate question.
- [BBPE16, 2602.01717](https://arxiv.org/abs/2602.01717): representation experiment; no automatic reduction in CTC acoustic frames.
- [Vividh-ASR, 2605.13087](https://arxiv.org/abs/2605.13087): speech-condition evaluation and adaptation dynamics, not a universal curriculum.
- [One-bit Conformer ASR, 2505.21245](https://arxiv.org/abs/2505.21245): later precision research; compression alone does not prove packed streaming execution.
- [dLLM-ASR, 2601.17902](https://arxiv.org/abs/2601.17902): prior-guided diffusion/refinement precedent at a substantially larger scale.
- [MDM-ASR, 2602.18952](https://arxiv.org/abs/2602.18952): non-autoregressive quality/efficiency comparison; not universal speed superiority over CTC.
- [Mercury 3](https://www.inceptionlabs.ai/blog/introducing-mercury-3) and [voice cookbook](https://docs.inceptionlabs.ai/cookbooks/realtime-voice-assistant): language-response research; separate STT/TTS responsibilities.
- [Colab FAQ](https://research.google.com/colaboratory/faq.html): compute availability and I/O reference for the resumable workflow, not a fixed GPU entitlement.

Study concepts and write owned implementations. Only separately approved compatible open weights may enter a declared lineage; external model code, processors, engines, generated labels and verifier decisions remain outside this plan. Novelty and product advantage require measured results and a separate prior-art review.

## Voxtral 3 research overlay, 2026-10-20

[The Voxtral 3 assessment](VOXTRAL_3_STREAMING_RESEARCH.md) sharpens the existing compact execution, precision-aware training, bounded state, selective computation and Indic evidence lanes. It introduces no sixth architecture lane, external runtime dependency or replacement for the fixed bounded streaming baseline.

Proposed SHR-VOX-CONTEXT-01, SHR-VOX-COMMIT-01, SHR-VOX-RATE-01, SHR-VOX-TURN-01 and SHR-VOX-START-01 are unrun overlay cards. They refine context/commit/rate/turn/startup controls, not new mandatory milestones. Diffusion, learned routing and adaptive execution remain experiments rather than locked architecture.

Compare fixed-delay, uncertainty-only and uncertainty-plus-type-risk policies at matched budgets. Include missing-candidate recovery, incorrect risk labels, no/correct/irrelevant/confusable context, and accepted-case audits. Context or same-model agreement cannot verify acoustic content. Declare maximum lookahead/retries/queue depth and preserve alternatives or abstain when budgets expire.

Known-text [CTC alignment](CTC_FORCED_ALIGNMENT_PLAN.md) produces separately reviewed timing proposals, not trusted recognition labels or a live commitment oracle. [Pocket/Gradium synthesis](POCKET_TTS_AND_GRADIUM_PHONON_RESEARCH.md) stays later than ASR. Neither path authorizes external teachers, aligners, models, training material or compute runs.

## Memory-Lifetime Overlay, 2026-10-23

[The memory-lifetime research plan](HATCHZIP_INSPIRED_MEMORY_LIFETIME_RESEARCH.md) extends compact execution, bounded state and selective repair within the same five lanes. It does not change ASR-first ordering or select a codec, kernel, attention mechanism or new model.

ASR-MEM-02 formalizes buffer reuse after profiling, separate from ASR-MEM-01's INT8 control. SHR-LIFE-PACK-01 tests fixed-representation expansion/packed execution only for a measured bottleneck. SHR-LIFE-REPAIR-01 extends SHR-REPAIR-01 with dependency-aware bounded retention and explicit expired/unavailable outcomes; it must audit lost opportunities and confident non-escalated errors.

Preserve original-source permission and sample/revision identity. A summary cache is not arbitrary acoustic replay, and transcript commitment does not authorize deletion of requested recording data. Keep session recovery, in-memory reuse and resumable training checkpoints separate. Diffusion, custom kernels, learned routing, TTS and general decision models remain optional later work. All new controls are planned and unrun.
