# Indic Evidence, Typed Forms and Adaptive Compute

**Date:** 2026-10-18  
**Status:** Research design; no implemented model, approved artifact, dataset collection, experiment or measured advantage.  
**Scope:** Shruti speech models/runtime and Bolio's consuming experience, with a separate aKriti document-evidence bridge.

## 1. Research objective, not a novelty claim

Investigate whether local Hindi/English/Hinglish dictation can reduce critical names/numbers/units errors and review effort under a measured memory and latency budget, while preserving what the acoustic model actually recognized.

The target is not a collection of fashionable model architectures. It is a reproducible quality/resource frontier: fewer unsupported corrections at a declared review rate, or less compute at matched critical-error risk. A combination of existing techniques is not automatically a new algorithm or a durable business moat.

Keep the Zero DSP/tensor/CTC learning path first. Extend the current five research lanes rather than replacing them: compact execution, precision-aware training, bounded streaming state, selective compute and Indic accuracy. TTS and full-duplex remain separately gated later capabilities.

The [ownership lock](OWNERSHIP_AND_LICENSING.md) remains binding. No external model implementation, teacher output, generated labels, verifier, TTS audio or processor is imported. Approved open-weight initialization requires its own artifact manifest. Study published methods independently; an attractive research result is not artifact approval.

## 2. Audit of the supplied deep-research report

The report is useful as a proposal. Its embedded chat citation IDs are not repository evidence. The primary references below were checked independently; literature gains do not establish a Shruti result.

| Claim or proposal | Assessment and change to our plan |
|---|---|
| Spoken and written forms should coexist | Strong design/evaluation priority; our existing transcript already separates verbatim and normalized views. Add typed semantics without erasing either |
| Ahenk can motivate ASR augmentation | Method reference only; external synthesized teacher material is blocked by our ownership policy |
| Synthetic diversity matters | Supported in particular published setups; not permission to generate a single-voice Hinglish corpus or expect transferred gains |
| Shared encoder plus ASR/activity/future heads | Plausible later hypothesis, not a demonstrated free reuse of the recognizer |
| Selective recurrence gives an average 1.3-unit cost | Illustrative arithmetic, not a device result; gate, replay, loading, scheduling and missed-hard-case costs are absent |
| Small TTS student proves tiny multilingual training is easy | No; inherited pretraining, speaker coverage, decoder cost and dataset lineage remain separate |
| Timestral belongs in the acoustic path | No. Dedicated future-activity/turn research is closer to the eventual interaction problem |

Do not adopt arbitrary 150 MB or latency targets as established feasibility. Declare a device-specific budget before each authorized experiment, then report actual process memory and tail latency.

## 3. Independently checked research map

| Primary reference | Verified lesson | Transfer boundary |
|---|---|---|
| [Dual-Form ASR](https://arxiv.org/html/2609.02901v1) | Separate spoken/written supervision and required-versus-forbidden normalization evaluation | Chinese study; its LLM generate-and-judge labels are not an allowed import |
| [Universal-2-TF](https://arxiv.org/abs/2501.05948) | Token classification and selective sequence generation can separate formatting responsibilities | Study the decomposition; no external formatter/runtime adoption |
| [WCTC-Biasing](https://arxiv.org/html/2506.01263v1) | Acoustic keyword spotting and intermediate conditioning can support contextual recognition without TTS | Japanese, compatible self-conditioned/intermediate CTC structure; not a plug-in for any plain CTC model |
| [Selective contextual biasing](https://www.isca-archive.org/interspeech_2023/harding23_interspeech.html) | Context can help rare words while over-biasing harms common words | Evaluate irrelevant context and near-miss names, not just helpful vocabulary |
| [Hard-negative contextual phrases](https://www.isca-archive.org/interspeech_2023/bleeker23_interspeech.html) | Similar but incorrect phrases expose contextual confusion | Independently build eligible phrase fixtures; no mining private user content by default |
| [Early-exit ASR](https://arxiv.org/abs/2309.09546) | Dynamic depth has prior art and requires suitable training/exit selection | Early exit is not shared-weight recurrence or proof of streaming-cache compatibility |
| [Conformal Risk Control](https://arxiv.org/abs/2208.02814), [selective risk control](https://arxiv.org/abs/2603.24704), [selective conformal calibration](https://arxiv.org/abs/2512.12844) | Evaluate error among accepted cases as well as coverage | Method assumptions and held-out calibration matter; no per-word truth guarantee |
| [Voice Activity Projection](https://aclanthology.org/2022.sigdial-1.51/), [HiThink Turn](https://arxiv.org/html/2609.34096v1) | Future activity, completeness, response intent and playback state are distinct | Future D2 research; external weights/labels and multimodal requirements are not automatically approved |
| [Synthetic augmentation study](https://arxiv.org/abs/2503.08954), [code-switching augmentation](https://arxiv.org/abs/2601.00935) | Benefits depend on the synthesis/data setup | Not Hindi/Hinglish evidence or a training-material exception |
| [IndicVoices-R](https://arxiv.org/abs/2409.05356) | Diverse Indian voices and paired speech representations are valuable research references | Enhanced-audio pipeline, rights, consent and artifact eligibility require separate review |

The augmentation study reports 11%/up-to-35% relative WER gains in its specified English setups; the code-switching paper reports Chinese-English MER changes from 12.1/17.8 to 10.1/16.0. These are different metrics/tasks, not a forecast of our gains.

Two important qualifications from the methods: Dual-Form ASR uses generated/judged supervision, and WCTC's test keyword inventories are derived using reference recognition errors. Our primary evaluation must instead use vocabulary available before seeing test references. An oracle context list is a separately labelled upper-bound diagnostic, never the headline product result.

## 4. Priority one: evidence-preserving typed transcript forms

```text
Retained audio reference and stable timing
    -> model-verbatim transcript and alternatives
    -> candidate entity/span interpretation
    -> typed value with explicit support status
    -> written presentation as a separate view
    -> Bolio / LibreOffice preview
    -> approved insertion or action, separately recorded
```

The spoken transcript is a model hypothesis about audio, not infallible acoustic truth. Typed interpretation must retain alternatives and source references rather than laundering a recognition error into an authoritative number.

Distinguish at least `normalize_required`, `preserve_literal`, `ambiguous`, and `unsupported`. A phrase denoting 125000 is not automatically money; currency requires explicit source/context support. Dates, identifiers, phone numbers, quantities and spreadsheet cell references require different types and evaluation.

Use decimal strings or exact integer-plus-scale values for money/measurements rather than an unspecified floating-point number. Record units, locale, rule/lexicon version and whether support is explicit or inferred. Never silently romanize native scripts.

Proposed fields extend, rather than replace, [ShrutiTranscript](TRANSCRIPT_SPEC.md). Serialization/version migration remains future engineering. An interpreted cell address does not authorize spreadsheet editing, and a stable transcript commit does not mean the request is approved.

## 5. Priority two: an owned Indic hard-case and counterfactual benchmark

Start with contracts and independently labelled text pairs. Once a recognizer and appropriate recording consent exist, add real audio grouped by speaker/session/device. Keep training, calibration, development and sealed evaluation separate.

| Slice | Positive and counterfactual cases |
|---|---|
| Names | Correct document vocabulary versus a similar wrong name and no helpful context |
| Numbers/units | Quantity versus identifier; decimal changes; unit removal; negation and corrections |
| Hindi/Hinglish | Intra-sentence language changes and native-script preservation |
| Formatting | Required expansion versus idioms/names/phrases that must remain literal |
| Document context | The document contains A but the speaker deliberately says B; follow the audio rather than force A |
| Silence/noise | Non-speech, keyboard noise, fan/echo and clipped starts; no invented text |
| Streaming | Pauses, self-correction, chunk boundaries, alternatives and commit stability |

A first recording slice might contain 30-60 clips from several independently consenting speakers, with session/speaker-separated splits; that is a mechanics pilot, not a population-quality claim. Language/accent coverage and confidence intervals require a larger planned collection.

Evaluate spoken WER/CER, typed value-and-unit accuracy, required-normalization recall, forbidden-normalization changes, named-entity errors, false contextual insertions, partial churn, false commits and human correction time. Report denominators and uncertainty, not only a mean score.

With aKriti, create paired document/audio fixtures whose contexts intentionally agree or disagree. These test whether cross-product context helps without overriding independent evidence. Keep private source documents out of public fixtures and model training by default.

## 6. Cheaper context research before a TTS dependency

Explore candidate-level acoustic scoring and bounded vocabulary on the working owned CTC baseline before investing in synthesis. A pronunciation/name list should propose hypotheses, not manufacture evidence.

First compare no context, a small correct context, an irrelevant context and a confusing context at fixed candidate budgets. Keep a null/not-present outcome. Candidate alignment alone is not proof that the word was spoken; compare against alternatives and labelled negatives.

Only investigate intermediate keyword spotting/conditioning when the owned model actually has suitable trained intermediate CTC heads and self-conditioning. The reference's retraining-free claim assumes that compatible structure; it does not remove the need to build/train our own appropriate base.

Cap context size, record its permitted source and expire stale vocabulary. User correction can update an explicit local lexicon with permission; it must not silently modify global weights or suppress competing acoustic candidates.

## 7. Bounded decision kernel, not an agent parliament

Begin with deterministic routing and recorded thresholds. Later compare a compact classifier if it measurably improves routing at the same critical-error risk and resource budget.

An owned acoustic verifier first emits source-linked candidate support, sufficiency assessments, uncertainty and failures. Product-policy outcomes include `keep_candidate`, `retry_audio_span`, `request_more_context`, `defer` and `needs_human_review`; they are not a universal neural action-label set. The controller separately applies risk, permissions and budget. Record concise source-linked reasons, not hidden reasoning traces.

The kernel cannot recover evidence absent from its inputs. Repeated passes of one checkpoint are correlated. Multiple prompts, restored audio variants or multiple exits are not independent voters merely because they agree. Compare error overlap on labelled examples before claiming complementary evidence.

Preserve separate model, calibration and action-policy versions. A high gate score or future-activity probability does not authorize transcript commit, playback interruption or a document action by itself.

## 8. Adaptive compute: staged experiments and honest accounting

Start with external span reprocessing after a fixed-depth baseline. Then compare fixed shared-depth models. Only after streaming equivalence is understood should adaptive recurrence or early exits be considered.

```text
Expected work = frontend + base + gate
              + expected selected extra work
              + replay/state rebuild + loading/I/O + commit work
```

Extra-stage resident weights and caches do not shrink in proportion to the fraction of spans escalated. Loading a second model on demand can reduce steady residency but worsen cold/tail latency. Measure rather than infer either tradeoff.

Report difficult-case routing misses, especially confident wrong outputs. A gate that saves compute by never selecting hard cases is not a successful optimization. Audit a fixed random subset of non-escalated cases during evaluation to detect this failure mode.

Recurrence across depth differs from recurrence across time. Varying chunk depth can invalidate caches, conditioning and alignment. Require a defined state/replay policy and comparison with an appropriate full recomputation control; do not mix untrained depth states or revise committed transcript history silently.

Calibration data must be held out from fitting the router and evaluated on a further test split. Conformal/selective methods require their actual assumptions and loss definitions; overlapping frames from one utterance are not independent calibration examples. Distribution shift across microphones, languages and accents requires separate reporting or a conservative defer policy.

## 9. Future heads and synthesis remain later lanes

For D2, first compare a silence/endpoint baseline with a separate causal activity predictor. Only then test a shared ASR representation at matched receptive field and compute. Sharing can hurt recognition or lose prosody; head overhead, label needs and negative transfer must be measured.

Current VAD, future activity, semantic completeness, response intent, playback state and diarization are different variables. Single-microphone input does not provide perfect speaker labels for free. Future targets may supervise training, but inference must consume only permitted past/present inputs.

An owned TTS augmentation lane is eligible only after a real ASR baseline, owned synthesis/data pipeline, rights/consent review and approved budget exist. Compare real-only and equal-update/equal-compute real-plus-synthetic conditions; vary one mixture/diversity factor at a time. Never put synthetic samples in the real final test set.

Weight interpolation is only a later controlled experiment between parameter-compatible checkpoints from the same approved lineage, tokenizer and architecture. Mixing unrelated models is not meaningful. Check Hindi/Hinglish gains against unchanged general-language performance; do not inherit the reference's preferred mixing coefficient.

## 10. Chronological cards

| Card | Prerequisite and isolated question | Promotion evidence |
|---|---|---|
| SHR-EVID-01 typed forms | Schema/fixtures only; typed semantics versus formatting-only baseline | Fewer critical value/unit errors without more forbidden rewrites |
| SHR-EVID-02 hard cases | Eligible real recordings and owned ASR baseline | Reproducible speaker-separated category scores and counterfactual failures |
| SHR-CONTEXT-01 | Working baseline; no context versus one fixed context policy | Better target names with no unacceptable irrelevant-context insertion increase |
| SHR-GATE-01 | Fixed candidate/second-stage outputs and labelled calibration/test splits | Risk/coverage and correction-time improvement including gate overhead |
| SHR-DEPTH-01 | Fixed-depth and fixed-recursion controls, bounded-state contract | Memory/work reduction at matched risk; later adaptive state equivalence |
| SHR-FLOOR-01 | Streaming baseline, eligible turn labels and causal inputs | Endpoint/response latency versus interruption/false-endpoint tradeoff without ASR regression |
| SHR-SYNTH-01 | Owned eligible synthesis and real-only control, separate authorization | Real held-out improvement at equal training budget, with provenance |

All cards are planned and unrun. Set sample, time and memory limits before execution. An initial profiling/evaluation slice can be limited to 30 minutes after authorization; training, recordings and downloads need separate approval/budgets. No device-fit, accuracy, energy or novelty claim is delivered here.

## 11. What could become defensible

Potentially durable advantages are the permitted real failure corpus, critical-entity/forbidden-normalization evaluation, bounded runtime, fast correction UX and trustworthy cross-device/LibreOffice integration. They require repeated delivery and measured user benefit. Small parameter counts, publicly known layers, an open-weight fork or seven agreeing prompts are readily reproducible on their own.

Keep personal learning local and reversible by default: lexicon entry, confirmed pronunciation or scoped presentation preference. Reusing a correction for training is a separate explicit opt-in with provenance, permitted use and deletion/release policy. Do not call a model already trained on data automatically unlearned when a file is deleted.

An open-source model/runtime can coexist with paid applications, support, packaging or institutional deployment. This is a product hypothesis, not a funding promise. The differentiator should be demonstrated lower correction burden and useful local performance, not collection of private recordings as an undisclosed moat.

## 12. Cross-project bridge

Share the abstract pattern of source references, alternatives, decision reasons, calibration identity, budgets and consent. Do not force audio timing and image geometry into one modality schema or assume one neural backbone handles both.

The document-side plan is `../../aKriti/docs/akriti-evidence-and-adaptive-compute-research-plan.md`. aKriti remains general-purpose; Vinti is downstream. Cross-modal agreement is supporting information, not independent proof when sources or models depend on one another.

## 13. Streaming-First Correction and Selective Recovery, 2026-10-20

Read [Selective Refinement, Shared Depth and Diffusion](SELECTIVE_REFINEMENT_AND_DIFFUSION_RESEARCH_PLAN.md) and [Resumable Colab Experiments](COLAB_RESUMABLE_EXPERIMENT_WORKFLOW.md). These refine the queue without replacing the five research lanes or transcript contract.

1. Zero must progress from tiny-set overfitting to independent unseen-audio evaluation.
2. Tiny establishes fixed-depth bounded streaming and partial/commit behavior before product-facing shared-weight/auxiliary-loss comparisons.
3. Profile the ordinary control and isolate INT8; optional offline laboratories do not establish streaming promotion.
4. Measure candidate coverage, including names/numbers and code switches, before testing selective repair. Fixed-candidate ranking cannot recover an absent correct reading; a bounded acoustic reread is a separate condition.
5. Audit non-escalated errors and account for gate, context, replay, buffering and cold-model costs. A low escalation fraction is not success by itself.
6. Consider adaptive depth, masked/diffusion refinement or lower-bit execution only as controlled follow-ups to the measured bottleneck. None is locked architecture or required for the first usable model.

Aurora's topology is consecutive reuse of each unique block with application-specific normalization, not repeated whole-stack traversal. CTC output token fertility does not automatically reduce acoustic encoder frames. Intermediate CTC supervision does not certify exit confidence or independent voters. Vividh-ASR's curriculum results are language/adaptation-specific; hard-first is not a universal from-scratch recipe.

Bound audio/feature retention by permission, horizon and memory budget. Preserve interval/revision provenance, but do not record indefinitely or silently rewrite committed text. If the supporting source is missing or expired, retain ambiguity. aKriti image geometry and Shruti acoustic timing remain separate evidence contracts.

Colab can broaden training capacity beyond the laptop, while local device metrics remain mandatory for deployment. Full-state compatible recovery, a hardware-change branch and weights-only restart are distinct. The new SHR-STREAM-BASE-01, SHR-AURORA-CTRL-01, SHR-INTERCTC-01, SHR-REPAIR-01, SHR-DIFF-01 and SHR-COLAB-RESUME-01 cards are planned and unrun; no new model, checkpoint, framework, dataset or performance result is adopted here.

## 14. Shared Contract and Research Corrections, 2026-10-22

[Shared Local Decision v0](SHARED_DECISION_CONTRACT_V0.md) and [Local Dictation Research](LOCAL_DICTATION_AND_TYPED_DECISION_RESEARCH.md) incorporate the twelve-project assessment and decision-model audits without changing ASR-first sequencing.

Share protocol/runtime bookkeeping and calibration/evaluation tools with aKriti, not acoustic/visual encoders or fitted probabilities. Different heads are the default; sharing requires measured positive transfer.

Retain five lanes: actual compact execution, controlled PTQ/QAT, bounded streaming state, selective acoustic repair with complete costs, and Hindi/Indian-English/Hinglish fidelity. Start with the fixed control and profiled INT8, not custom kernels, extreme bits or a universal model.

SHR-DEC-CONTRACT-01 drafts evidence/candidate/failure fixtures alongside learning. SHR-DEC-CAL-01 tests scoped calibration, absent/contradictory evidence, choice changes, missing correct candidates and language/precision shifts. SHR-JEV-EXP-01 is later general natural-language decision research, not a recognizer requirement or a 20-100M size commitment.

A task-specific head is not general zero-shot understanding. Scores are option-conditional; confidence is not sufficiency; abstention needs labels and evaluation. An ordinal mean is not automatically a risk score. Use separate fit/calibration/sealed groups and report critical risk/coverage, counts, intervals and repair harm. Proposed numerical targets are not validated thresholds.

The proposed Shruti-Hard-HI-EN set uses eligible independently labelled real audio and context available before decoding. It has not been collected/released by this note. Contradictory-context training, selective correction and low-bit methods have prior art; no novelty or moat follows automatically.

All new cards are planned and unrun. aKriti's EXP-046 through EXP-049 evaluate visual decisions separately. No external model, SDK, verifier, teacher output or labels are adopted. Optional Colab remains separately authorized/resumable; local deployment still needs target-device evidence.
