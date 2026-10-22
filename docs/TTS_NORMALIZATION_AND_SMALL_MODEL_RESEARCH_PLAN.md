# Future TTS: Indic Normalization and Small-Model Research Plan

**Date:** 2026-10-18  
**Status:** Planned learning and research only; no TTS implementation, approved model, training run or measured result.  
**Priority:** Speech recognition remains first. This is a separate later capability, not a replacement for the Zero/Tiny/Small/Core ASR plans.

**2026-10-20 overlay:** [Pocket TTS and Gradium Phonon](POCKET_TTS_AND_GRADIUM_PHONON_RESEARCH.md) adds compact synthesis and native-runtime references. [Owned CTC alignment](CTC_FORCED_ALIGNMENT_PLAN.md) specifies a later data-preparation path. [Voxtral 3](VOXTRAL_3_STREAMING_RESEARCH.md) sharpens streaming/context/turn experiments while leaving TTS later. None is an approved artifact or locked architecture.

## 1. Purpose and boundaries

Investigate an owned, local text-to-speech path for future LibreOffice read-aloud and Bolio playback. Start with faithful pronunciation and intelligibility, not emotion imitation, voice cloning, a universal multilingual model or a full-duplex assistant.

Shruti owns speech models, normalization contracts, timing and runtime behavior. Bolio is the cross-device consuming application. aKriti can provide verified document text through an explicit adapter; its document reading, evidence and action authority remain separate.

The external-artifact lock in [Ownership and Licensing](OWNERSHIP_AND_LICENSING.md) applies unchanged. Do not import Ahenk/EMA, Pocket TTS, Gradium or Voxtral model code, processors, aligners, pipelines, external voice assets, teacher audio, generated labels or verifier decisions. Model, voice and codec weights each need a separately approved experiment and exact manifest lineage. An open license is not automatic approval of an artifact or its companion components.

Architecture ideas may be independently implemented. Any later internal distillation material must come from an owned Shruti teacher under the approved data/weight contracts, not from repackaging a reference model's outputs as a dataset.

## 2. Source assessment: Ahenk

Primary sources reviewed on 2026-10-18:

- [Project and evaluation](https://github.com/ozguradmin/ahenk-turkish-tts).
- [Large-model card](https://huggingface.co/ozgurguler/ahenk-tts-tr).
- [Small-model card and training recipe](https://huggingface.co/ozgurguler/ahenk-cep-tr).
- [Text-normalization design](https://github.com/ozguradmin/ahenk-turkish-tts/blob/main/docs/TRNORM.md).
- [Small-model inference reference](https://github.com/ozguradmin/ahenk-turkish-tts/blob/main/tts/small/ahenk_cep.py).
- [Browser deployment description](https://ozguradmin.github.io/ahenk-turkish-tts/).

### Classification

Prototype the normalization, evaluation and small-model ideas independently. Watch compact synthesis and browser deployment as later research. Do not adopt an external speech engine or infer an ASR improvement from this TTS release.

### What the release establishes as a reference

| Source observation | Interpretation for Shruti |
|---|---|
| Large Ahenk is a VoxCPM2 adaptation; Cep is a separate pretrained EMA Lightning student | Small-model adaptation is not the same as quantizing the large model |
| Cep reports 8.6M parameters and about 34 MB FP32 weights | Useful model scale reference, not our ASR tier target or a peak-RAM measurement |
| The small-model recipe uses 4.5 hours of generated speech and a laptop GPU with 8 GB VRAM | Motivates bounded adaptation research; does not establish fit on an RTX 2060 with 6 GB |
| The browser page describes about 17 MB of models plus 6 MB of text processing | Download bytes, native FP32 weights and process memory are distinct |
| Code is listed as Apache-2.0 and released weights as CC BY 4.0 | Check each artifact, dataset and inherited checkpoint separately |

These are source-reported descriptions, not reproduced results. The base small model's training-data provenance is partly undisclosed, so a permissive weight declaration does not provide complete data lineage.

### Evaluation cautions

The project's TR-Zor set contains 155 difficult Turkish sentences, with a separate 20-sentence long-form set. Its WER is computed by transcribing synthesized speech with an ASR judge. That is a synthesis intelligibility proxy, not the accuracy of a newly released speech recognizer. Automatic naturalness scores and a one-listener comparison are not a population MOS study.

The small model does not reproduce all the large model's expressive capabilities. Reported desktop CPU RTF does not establish first-audio latency, phone performance, energy use or browser parity. This assessment did not execute the browser demo or audit its network behavior.

## 3. Owned synthesis flow

```text
Original text and stable source spans
    -> explicit language, locale and reading mode
    -> typed entities and ambiguity checks
    -> spoken-form plan, preserving original text
    -> text units and pronunciation representation
    -> duration/alignment and acoustic generation
    -> audio decoder or vocoder
    -> bounded playback chunks and source highlighting
    -> Bolio / LibreOffice through an explicit adapter
```

Do not overwrite document text with pronunciation expansions. Do not put an unrestricted text-rewriting LLM before playback: a fluent paraphrase can change a name, amount, unit or negation.

Forward normalization for TTS, inverse normalization for dictation and normalization for scoring are separate functions. A display-format conversion must not silently replace Shruti's source transcript or imply lossless inversion where several written forms have the same pronunciation.

## 4. Indic normalization: first useful engineering lane

Start with one declared language/locale and a small owned fixture set. Hindi/English examples motivate the design, not a claim of coverage across all Indic languages.

| Entity | Questions the implementation must resolve |
|---|---|
| Money | Lakh/crore versus international grouping, currency, decimal units and mixed-script digits |
| Dates | Locale and context; ambiguous `03/04/2026` must not be guessed silently |
| Times | Clock format, time zone when supplied, duration versus time of day |
| Numbers | Quantity, identifier, year, ordinal, phone number or section number |
| Units | Decimal magnitude, unit expansion, capitalization and compound units |
| Names and abbreviations | Explicit pronunciation entries, language switching and letter-by-letter modes |
| Mixed scripts | Native-script preservation, Unicode normalization and user-selected pronunciation language |
| Document structure | Headings, tables, captions, lists and meaningful reading boundaries |

An amount such as `1,25,000` is not a phone number. A decimal such as `1.5 mg` must not become `15 mg`. A date, identifier and legal section can share digits but require different spoken forms. These are typed interpretation problems before they are acoustic-model problems.

### Proposed speech-plan fields

| Field | Purpose |
|---|---|
| Source/span identity and revision | Resolve playback to the immutable input text |
| Original text and offset convention | Preserve source characters and define code-point/byte indexing explicitly |
| Locale, language and reading mode | Avoid implicit date, number and abbreviation conventions |
| Entity type and canonical value | Preserve numeric meaning and units independently of surface spelling |
| Spoken representation | Input for synthesis, separate from original/display text |
| Rule/lexicon version and decision status | Reproduce the expansion and expose unresolved ambiguity |
| Source-to-spoken mapping | Highlight original spans even when one token expands to several words |

A rule match is not automatically calibrated confidence. Unresolved cases should use a declared literal reading mode or ask for a choice; do not invent a precise pronunciation confidence value.

## 5. Acoustic model, decoder and runtime are separate budgets

Begin with a simple single-language, single-consented or appropriately licensed voice goal. A tiny overfit exercise can teach model execution but cannot establish useful general TTS.

| Component | Learning concepts | Measurements |
|---|---|---|
| Pronunciation/text representation | Unicode, graphemes, phonemes, tokenization and lexicons | Vocabulary coverage and meaning-preserving expansions |
| Duration and alignment | Monotonic alignment, duration prediction and masking | Omitted/repeated words and chunk-boundary behavior |
| Acoustic generation | Conditional generation, latent representations and flow matching as one candidate | Intelligibility, naturalness, model/activation memory |
| Sampler | Euler integration, number of function evaluations and classifier-free guidance | Step/quality tradeoff and actual work per audio second |
| Audio decoder/vocoder | Latent-to-waveform reconstruction and sample rate | Decoder bytes, artifacts, audio throughput and buffering |
| Runtime | Contiguous buffers, shape buckets, thread limits and precision | Peak memory, cold load, first-audio latency, RTF and energy |

The reference sampler iterates and can evaluate conditioned/unconditioned inputs for guidance. A small parameter count does not remove repeated compute. Fewer steps, lower precision and reduced output sample rate are separate experiments; none is a free quality-preserving optimization.

For the RTX 2060 6 GB, a small-model exercise is a plausible investigation, not a promised training configuration. Use short clips and bounded batches only after profiling; count gradients, optimizer state, decoder, activations and allocations. Pocket's recipe-specific consumer example is around 16 GB, not evidence of 6 GB fit. Colab is optional if the actually assigned device fits; reuse [the resumable workflow](COLAB_RESUMABLE_EXPERIMENT_WORKFLOW.md) after separate authorization. Model-file size does not establish training feasibility.

## 6. Chronological development and learning gates

These are future milestones, not calendar commitments or authorization to execute training.

| Phase | Work | Exit artifact |
|---|---|---|
| T0: preserve ASR priority | Continue PCM/features/CTC foundations; specify a small pronunciation exercise separately | Explain ASR versus TTS, waveform units and source-preserving normalization |
| T1: normalization only | Own a typed number/date/unit parser and spoken-form fixtures for one locale | Reproducible rule/lexicon version and independent expected outputs |
| T2: evaluation design | Freeze seen/unseen texts, speakers/voices where applicable and critical entity cases | Intelligibility, meaning, naturalness and runtime scoring plan |
| T2a: optional owned alignment | After the owned ASR unseen-audio gate, align independently supplied eligible text using owned CTC emissions | Reviewed source-sample timing proposals, mismatch false-accept report and split-safe manifest; no automatic transcript verification |
| T3: small synthesis learning | Owned acoustic/decoder exercise; approved open-weight initialization only if separately authorized | Declared checkpoint lineage, limits and a float control |
| T4: compact execution | Profile first; isolate steps, guidance, precision and chunking changes | Quality versus first-audio/RTF/peak-memory report |
| T5: native/browser packaging | Owned frontend/runtime boundary with ordinary numerical/audio primitives | CPU/WASM or GPU backend parity and explicit offline/download policy |
| T6: consuming products | Bolio playback and optional LibreOffice read-aloud | Cancellation, source highlighting, accessibility and user control |

The ASR family sizes and phase gates remain unchanged. A future TTS variant needs its own manifest and measured budget; Ahenk/Pocket/Phonon sizes are not new Shruti Tiny requirements. Continuous latents, flow/drifting objectives and optional teacher/student distillation are comparisons against a float control, not locked architecture or a mandatory teacher prerequisite. T2a must not block Tiny's streaming baseline.

## 7. Planned bounded experiment cards

| Card | Controlled question | Proposed scope and gate |
|---|---|---|
| TTS-NORM-01 | Does typed normalization preserve intended reading better than literal character expansion? | Owned fixtures for one locale; include ambiguous dates and number-role negatives; no model download |
| TTS-EVAL-01 | Can the evaluation detect errors hidden by shared normalization or an ASR judge? | Seed wrong amounts, units, negations and names; independent semantic labels and human listening |
| TTS-SYN-01 | Does a small owned or explicitly approved initialized model generalize beyond the learning clips? | Fixed held-out texts/audio, float control and separately authorized compute/data budget |
| TTS-RUN-01 | Which single runtime change improves the quality/latency/memory tradeoff? | Freeze texts/checkpoint/device; vary steps, guidance or precision separately |

All cards are planned and unrun. An owned ASR round-trip is a later diagnostic, not a source of training transcripts, sole truth judge or external verifier dependency. Known-text alignment produces separate derived timing proposals over eligible supplied text; segments need independent review and explicit eligibility before later training use.

TTS-LATENT-01, TTS-OBJECTIVE-01 and TTS-DISTILL-01 are specified in [the Pocket/Phonon overlay](POCKET_TTS_AND_GRADIUM_PHONON_RESEARCH.md). ALIGN-CTC-01/02/03 are in [the alignment plan](CTC_FORCED_ALIGNMENT_PLAN.md). No card authorizes downloads or compute.

## 8. Evaluation and promotion requirements

- Preserve exact amounts, units, dates, identifiers, names and negation; report those errors separately from aggregate WER/CER.
- Label expected spoken forms independently of the implementation being tested. Reusing one normalizer for both reference and output can hide systematic mistakes.
- Measure human intelligibility and listening quality with multiple independent listeners before making broad naturalness claims.
- Keep short/long text, code switching, unfamiliar names, tables and punctuation as distinct slices.
- Measure first-audio latency separately from total generation time and steady-state RTF.
- Report model, decoder, normalizer and runtime download bytes separately from resident/peak memory.
- Compare cold/warm execution with declared CPU threads, GPU, backend and sample rate.
- Test interruption, cancellation and chunk continuity before a read-aloud integration is promoted.
- Require explicit ownership/license review and dataset manifests before any checkpoint or voice is distributed.

Synthetic speech must be identified as synthetic. Voice consent and permitted use require provenance; no unconsented impersonation or emotion presented as a real person's reaction. Expressive styles are optional later features, not a prerequisite for faithful read-aloud.

## 9. Adjacent compact models are not interchangeable

Small classification kernels, numerical forecasting models, ASR recognizers and TTS generators all produce different typed outputs and require different labels, losses and evaluation. A numerical model's CPU forecast time is not a speech latency result. Forecast quantiles are not confidence in a recognized word or a verifier vote.

The reusable principle is to use an appropriately scoped model or deterministic module for each job. Do not add an unrelated foundation model merely because its weights are small.

## 10. Relationship to current work

This plan complements [the learning map](LEARNING_MAP.md), [evaluation](EVALUATION.md), [runtime systems](RUNTIME_SYSTEMS_PLAN.md) and [ownership rules](OWNERSHIP_AND_LICENSING.md). It does not replace the ASR memory, recursive-depth, full-duplex or transcript-state plans.

No external dependency, teacher material, model approval, data download, benchmark, training run or product capability is created by this documentation update.
