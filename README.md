# Shruti

> 2026-11-05 research addendum: [Blueprint, November 2026](docs/BLUEPRINT_2026_11.md). A good open streaming Hindi model now exists (Nemotron-3.5, OpenMDW). Shruti's contribution moves to the per-word script renderer, dual-script vocabulary, selective second pass and a lattice-not-audio store. The public name must change (udgamlabs/shruti collision). Planned and unrun; ownership amendment pending.

Shruti is a local-first speech-to-text model family, runtime, and learning project.

The first objective is speech recognition. Text-to-speech, speaker diarization, meeting intelligence, and voice-driven actions are separate later capability lanes.

Shruti is not an application wrapper around a hosted speech API. License-compatible open weights may be evaluated or used as declared initialization material, but the project owns its data contracts, training code, model changes, evaluation, runtime interfaces, and product behavior.

## Model family

| Tier | Purpose | Initial scale | Primary runtime |
|---|---|---:|---|
| Shruti Zero | Learn and implement the full ASR path from scratch | 5M-20M parameters | local / optional Colab research |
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
- docs/SHARED_DECISION_CONTRACT_V0.md
- docs/LOCAL_DICTATION_AND_TYPED_DECISION_RESEARCH.md
- docs/LEARNING_MAP.md
- docs/TRANSCRIPT_SPEC.md
- docs/EVALUATION.md
- docs/RUNTIME_SYSTEMS_PLAN.md
- docs/MULTIMODAL_OPEN_WEIGHT_RESEARCH_PLAN.md
- docs/OWNERSHIP_AND_LICENSING.md
- docs/BOLIO_PRODUCT_LANE.md
- docs/BOLIO_CROSS_DEVICE_PLAN.md

## Memory efficiency research

Current ordering, 2026-10-22: Zero must recognize unseen audio; Tiny then establishes fixed-depth bounded streaming before product-facing shared-depth, adaptive-exit, general decision-model or diffusion comparisons. Small offline ablations remain useful learning exercises, not streaming capability claims. See [the corrected research sequence](docs/SELECTIVE_REFINEMENT_AND_DIFFUSION_RESEARCH_PLAN.md).

Read [Phonon-2 and MAI streaming research](docs/PHONON_2_AND_MAI_STREAMING_RESEARCH.md) and [ASR-MEM-01: runtime memory experiment](docs/ASR_MEMORY_EXPERIMENT_PLAN.md).

The first optimization milestone is a measured reduction in a working recognizer's peak runtime memory while preserving its accuracy and responsiveness. Download size, loaded weights, activations, streaming state, and runtime allocations are separate measurements. Start with profiling and INT8; lower-bit kernels and adaptive decoding follow only when the baseline identifies a useful opportunity.

These are research plans. No Phonon/Microsoft weights or runtime have been adopted, and no Shruti memory or accuracy improvement has been measured by this documentation change. Zero's runnable ASR baseline and unseen-audio evaluation remain prerequisites.

### Recursive depth and low-bit research

Read [Recursive and Low-Bit ASR Research](docs/RECURSIVE_AND_LOW_BIT_ASR_RESEARCH_PLAN.md) for the recursive-model announcement assessment, shared-depth CTC references, low-bit speech prior art and training-memory lessons.

The five lanes remain compact execution, precision-aware training, bounded state, selective compute and Indic accuracy. Study fixed recursion before adaptive exits, prove streaming-state transitions before changing chunk depth, and quantize only after ordinary controls. A depth exit is not a transcript commit; repeated agreement is not independent voting. Bolio remains the cross-device application lane.

All added cards are planned, not run. No external speech engine, weights, labels or training framework has been adopted, and no novelty or performance claim is made.

## Compute and resumable experiments

Read [the local/Colab workflow](docs/COLAB_RESUMABLE_EXPERIMENT_WORKFLOW.md). The RTX 2060's 6 GB VRAM is not the training ceiling: optionally authorized Colab resources can support larger owned experiments when the actual configuration fits. Local CPU/Mac/LibreOffice latency, full memory and sustained streaming must still be measured on their deployment targets.

The notebook should launch repository-owned code with pinned data/configuration, declared budgets and complete durable checkpoints. Compatible continuation, cross-hardware continuation and weights-only restart are distinct; none is proven by these plans. Cloud data transfer, downloads, paid compute and execution need their own authorization.

Diffusion, recoverable/adaptive computation and extreme quantization remain experiments, not selected architecture. Read [Selective Refinement and Diffusion Research](docs/SELECTIVE_REFINEMENT_AND_DIFFUSION_RESEARCH_PLAN.md) for Aurora topology, CTC tokenization, streaming-first ordering, candidate recovery and source references.

## Future TTS and Indic pronunciation research

Read [TTS Normalization and Small-Model Research](docs/TTS_NORMALIZATION_AND_SMALL_MODEL_RESEARCH_PLAN.md) for owned pronunciation contracts, chronological phases and planned synthesis/runtime experiments. [Pocket TTS and Gradium Phonon Research](docs/POCKET_TTS_AND_GRADIUM_PHONON_RESEARCH.md) adds compact-model/native-runtime references alongside Ahenk, with source and licensing limits.

The strongest near-term learning opportunity is source-preserving number/date/unit normalization for one explicit locale. Acoustic generation, audio decoding, expressive styles and browser/mobile deployment remain separate later gates. TTS model sizes do not redefine the Zero/Tiny/Small/Core ASR tiers.

[Owned CTC Forced Alignment](docs/CTC_FORCED_ALIGNMENT_PLAN.md) is an optional post-ASR path from independently supplied text to reviewed source-audio timings. It does not verify spoken words, generate trusted transcripts or automatically make segments training-eligible.

[Voxtral 3 Streaming Research](docs/VOXTRAL_3_STREAMING_RESEARCH.md) maps context biasing, commit/lookahead policy, bounded state and turn evidence to the existing research lanes. V3 API claims are separate from older open weights; risk-aware Indic commitment is a hypothesis, not a novelty or performance claim.

The ownership lock remains unchanged: no external speech engine, normalizer/aligner implementation, generated training material or teacher outputs are imported. Model, codec and voice weights each need approval and lineage. Speech recognition remains first; Bolio is the cross-device consuming product. Alignment/TTS are planned research, not delivered features, and must not block Tiny's fixed streaming baseline.

## Shared decisions and current dictation research

Read [Shared Local Decision v0](docs/SHARED_DECISION_CONTRACT_V0.md) and [Local Dictation and Typed Decisions](docs/LOCAL_DICTATION_AND_TYPED_DECISION_RESEARCH.md). This is design work, not an implemented schema or new model.

Share observations, evidence/version bookkeeping and calibration/evaluation tooling with aKriti, not a universal verifier. Shruti acoustic and aKriti visual heads remain separate with scoped calibration; product policy owns commit, replay, review and action permissions.

The twelve-project assessment distinguishes model work from integration, preview from causal streaming, code from weight licensing, and normalized text from acoustic evidence. General Jev-like decisions, shared weights and size targets remain later experiments. Target a measured Hindi/English/Hinglish critical-error/resource frontier, not an unmeasured superiority or novelty claim.

## Project principles

### Evidence and adaptive-compute research

Read [Indic Evidence, Typed Forms and Adaptive Compute](docs/INDIC_EVIDENCE_AND_ADAPTIVE_COMPUTE_RESEARCH_PLAN.md) for the independently checked research report, TTS-free contextual recognition candidates, realistic hard-negative fixtures and seven gated research cards.

Prioritize typed spoken/written views and an owned Hindi/English/Hinglish hard-case benchmark around the working ASR baseline. The transcript contract's research extension is a proposal, not an implemented schema migration. Selective recurrence, shared future-activity heads and owned synthetic augmentation remain later experiments; external teacher outputs remain blocked.

Potential differentiation comes from measured critical-error/resource tradeoffs, permissioned evaluation data, correction usability and local integration. No novelty, performance, model approval or durable business advantage is claimed by this plan.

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
