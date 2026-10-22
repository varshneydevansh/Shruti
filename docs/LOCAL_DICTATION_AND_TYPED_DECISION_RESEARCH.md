# Local Dictation and Typed-Decision Research

**Date:** 2026-10-22  
**Status:** Static-source research and proposed work; no installed-app audit, model adoption, benchmark, training or measured Shruti advantage.  
**Related:** [Shared decision contract](SHARED_DECISION_CONTRACT_V0.md), [Indic evidence plan](INDIC_EVIDENCE_AND_ADAPTIVE_COMPUTE_RESEARCH_PLAN.md), [Tiny plan](../Tiny/PLAN.md), [evaluation](EVALUATION.md).

## 1. Research question

Local dictation, compact downloads, dictionaries and cleanup already exist. Investigate a narrower result: fewer consequential Hindi/Indian-English/Hinglish dictation errors under a declared local memory, latency and review budget.

Keep recognition, inference runtime and application/normalization as separately evaluated layers. Bolio is the cross-device product, not the model name. aKriti owns document pixels and geometry; Shruti owns acoustic evidence. General Jev-like decisions are a later experiment, not their replacement.

This note consolidates the supplied report and the 2026-10-22 source assessment. Embedded chat citation tokens are not evidence. Links below are mutable public sources; refresh exact versions/licences before any separately approved artifact experiment. Publisher results are not our measurements and must not be pooled across different suites or normalization policies.

## 2. Twelve project references

### FluidVoice

[Application source](https://github.com/altic-dev/FluidVoice), [model research](https://fluidvoice.com/labs/fluid-speech-mini), [CoreML weights](https://huggingface.co/FluidVoice-Labs/fluid-speech-mini-coreml), [ONNX weights](https://huggingface.co/FluidVoice-Labs/fluid-speech-mini-onnx).

Native dictation, app-specific formatting and optional external enhancement. The source assessment found GPLv3 application code and a separately maintained private runtime; platform beta advertising does not establish parity.

Fluid Speech Mini is actual English model work, not merely a recognizer wrapper. The publisher describes noisy-student distillation and training near three-bit precision, and reports 253 MB CoreML packaging and about 277 MB running memory. These are its configurations and measurements, not Shruti evidence. Clean-teacher/noisy-student training and QAT are prior art; external teacher outputs are not imported into our owned path.

Published plans include a smaller Pico and multilingual support. Do not call a coming-soon model shipped or infer Hindi capability from English results.

### Handy

[Source](https://github.com/cjpais/Handy), [capability discovery](https://github.com/cjpais/Handy/blob/main/src-tauri/src/managers/model_capabilities.rs), [published model artifact](https://huggingface.co/handy-computer/parakeet-unified-en-0.6b-gguf).

MIT Tauri/Rust desktop dictation across Mac/Windows/Linux, with hotkeys, local recognition and insertion. Current code includes transcribe.cpp/GGUF-oriented capability discovery; the older Whisper/Parakeet-only description is incomplete.

Study unknown versus metadata-inferred versus loaded/runtime-supported capabilities. Code comments identify broader metadata probing as future work. A recognized architecture ID is not proof of native streaming, language quality, timestamps or device readiness.

### HEX

[Source](https://github.com/anomalyco/hex), [architecture](https://github.com/anomalyco/hex/blob/main/docs/README.md), [roadmap](https://github.com/anomalyco/hex/blob/main/ROADMAP.md).

MIT Rust/GPUI local dictation/commands with optional rewriting/actions. Windows/Linux beta availability does not establish macOS feature parity. Provider-backed rewriting is a distinct network/privacy route.

Study authoritative-audio ownership, streaming-to-complete-recording fallback, bounded sessions and recoverable transformations. Roadmap themes include shortcut/platform reliability, observability and release acceptance; documentary plans are not installed-OS proof.

### Plynn

[Source](https://github.com/31Carlton7/plynn), [polishing gate](https://github.com/31Carlton7/plynn/blob/main/Sources/PlynnKit/PolishGate.swift), [roadmap](https://github.com/31Carlton7/plynn/blob/main/docs/ROADMAP.md).

MIT native Swift/Apple-Silicon dictation using Parakeet/FluidAudio and optional local polishing, vocabulary, snippets and history. The inspected gate skips polishing for some short/clean-looking text and triggers on other surface features.

This is a latency heuristic, not acoustic confidence or semantic-preservation proof. Roadmap entries include CTC keyword boosting, multilingual support, selectable polishing models and meetings; some roadmap/code descriptions overlap, so do not infer unshipped status solely from an unchecked item.

### Fab

[Product](https://fab.run/), [Omarchy behavior](https://fab.run/omarchy/), [licensing](https://fab.run/license/), [releases](https://github.com/arach/fab-releases/releases).

Correct the earlier identity error: this is dictation plus screen capture/markup/context, history and device interaction, not a container runtime.

Preview Mac/Omarchy descriptions include focus-checked insertion, clipboard recovery/restoration, cancellation and microphone/playback coordination. Its licence page distinguishes proprietary Mac code from an MIT-described Omarchy application. Public binary releases were found; a public Linux implementation repository and exact default recognizer were not established in the assessment. Do not claim those were audited.

### Suniye

[Source](https://github.com/kishanhitk/suniye), [format-output policy](https://github.com/kishanhitk/suniye/blob/main/Suniye/Services/MagicFormatOutputPolicy.swift).

MIT SwiftUI local dictation with multiple recognizer choices, vocabulary, history and optional local/external Magic Format paths. Multiple selectable engines do not constitute an original acoustic model.

Study bounded malformed-output rejection and destination recovery. Syntactically valid output can still change a name, number or negation. No formal future roadmap was verified; optional telemetry/update/model downloads also mean local transcription is not equivalent to zero network traffic.

### OpenWhispr

[Source](https://github.com/OpenWhispr/openwhispr), [streaming lifecycle](https://github.com/OpenWhispr/openwhispr/blob/main/docs/orukeet-streaming.md), [model registry](https://github.com/OpenWhispr/openwhispr/blob/main/src/models/modelRegistryData.json).

MIT Electron/React product with local and separate cloud dictation, meeting and assistant routes. Source documents explicit buffering/flush, cancellation, language fallback and rollout gates. Continuous upload may return only one final transcript; call this transport streaming, not necessarily incremental words.

[Orukeet](https://huggingface.co/oruk/orukeet) uses Parakeet-derived frozen Gabor filter structure; [its paper](https://arxiv.org/abs/2609.10054) is separate from the two-shared-block Oruk recurrence announcement. Its described language list is not Hindi support. Do not adopt the engines, cloud backend or teacher pipeline.

### MiniVox / Vox

[Source](https://github.com/hudsonkit/vox), [MiniVox session](https://github.com/hudsonkit/vox/blob/main/apps/minivox/Sources/Minivox/MinivoxModel.swift), [model contract](https://github.com/hudsonkit/vox/blob/main/docs/models.md).

MiniVox is a minimal Mac dictation client; Vox also provides a daemon/SDK/CLI and optional providers. The inspected MiniVox defaults to CoreML Parakeet v3, preserves preview separately and performs a final completed-file transcription.

The provider documentation keeps liveTranscription false for its exposed file contract even where upstream models are streaming-capable. Apple/Nemotron foundations and a future runtime slice are not shipped model-backed partials. Optional Whistle support is a provider integration, not a new Vox recognizer. Package-level licences do not establish a blanket licence for every app.

### Spoken or Typed?

[Research artifact](https://github.com/gamedevCloudy/spoken-or-typed), [discussion/limitations](https://github.com/gamedevCloudy/spoken-or-typed/blob/main/paper/sections/discussion.typ).

Not a dictation app or a human-user evaluation of these products. It combines synthetic speech, ASR, cleanup, an LLM meaning judge and a time model. The authors acknowledge no human participants, limited noise/corpus coverage and no human validation of the judge on real outputs.

An experimental router saw intended text unavailable to a deployed product. Do not import its headline error percentages, synthetic material or judges as Shruti truth. Independently label real audio and stage-local changes, and measure meaning preservation and actual correction effort.

### Spoke

[Product](https://www.spoke.so/), [source](https://github.com/lolrazh/spoke), [sidecar](https://github.com/lolrazh/spoke/blob/main/local-stt/sidecar.py), [package metadata](https://github.com/lolrazh/spoke/blob/main/package.json).

Public Electron/MLX-sidecar code references quantized Whisper, Cohere, Parakeet and Nemotron variants. Study persistent/lazy model loading, bounded blockwise computation, framed messages and stage-level timing/memory.

The website's open-source description and inspected Proprietary package metadata require reconciliation. Public visibility is not a reuse grant. A partial/done protocol does not establish that every backend streams or that its memory benefit was measured here. No formal future roadmap was verified.

### Field Theory

[Source](https://github.com/afar1/fieldtheory), [engine selector](https://github.com/afar1/fieldtheory/blob/main/mac-app/src/utils/transcriptionEngines.ts).

A local-first voice/clipboard/screenshot context workspace, with an inspected Parakeet English/multilingual selector. Public application code is described as AGPL with differently licensed tooling and excluded infrastructure.

Relevant to Bolio's explicit context collection, not proof of a new speech architecture. Optional account/sync/sharing functions are separate privacy paths. Context must remain a hint when it contradicts audio. No formal future model roadmap was verified.

### Superwhisper

[Product](https://superwhisper.com/), [S1 Mini](https://huggingface.co/superwhisper/s1-mini), [quantized artifact](https://huggingface.co/superwhisper/s1-mini-GGUF).

Commercial dictation with modes, vocabulary, context and local/cloud choices; advertised platforms do not establish feature/offline parity. No main-application source implementation was verified in the assessment.

S1 Mini is English Qwen-derived text normalization, not ASR. Its normalization-token score is not speech WER or semantic-preservation proof. The model card has a custom licence with additional naming terms, not simply plain Apache. Study a separate normalizer contract, not automatic rewriting of acoustic truth.

## 3. Research ledger

| Primary reference | Owned experiment or lesson | Boundary |
|---|---|---|
| [Whisper](https://arxiv.org/abs/2212.04356) | Weak-supervision/encoder-decoder research foundation | Not our implementation or an adopted engine |
| [FastConformer](https://arxiv.org/abs/2305.05084) | Efficient acoustic encoding/downsampling | Fine Indic distinctions and complete device cost still need measurement |
| [Token-and-Duration Transducer](https://arxiv.org/abs/2304.06795) | Predict token durations to reduce decoder steps | Not a drop-in CTC speed claim |
| [Moonshine](https://arxiv.org/abs/2410.15608) | Variable-length efficient recognition | Clip efficiency is not sustained causal streaming proof |
| [SR-CEM](https://arxiv.org/abs/2607.29299) | Small score/rank confidence head | Include beam-generation cost; recalibrate for Hindi/Hinglish and precision |
| [Causal turn-aware supervision](https://arxiv.org/abs/2609.04225) | Causal labels and audio/context counterfactuals | English prototype; misleading-context training already has prior art |
| [Streaming CTC word spotting](https://arxiv.org/abs/2605.18222) | Carry vocabulary evidence across chunks | Context is not acoustic proof; suitable model structure matters |
| [Selective Lookahead](https://arxiv.org/abs/2609.37611) | Bounded per-decision wait/redecode | Attention-based result, not established CTC/Indic transfer |
| [X2Streaming-ASR](https://arxiv.org/abs/2609.08672) | Separate recognition content and commit timing | Optional later training experiment |
| [PMF-CEC](https://arxiv.org/abs/2506.11064) | Phonetic selective correction and retaining correct material | Prior art, not a novel Shruti mechanism already demonstrated |
| [Towards One-bit ASR](https://arxiv.org/abs/2505.21245) | Co-training/stochastic precision | Does not establish packed CPU execution or bounded activations |
| [Dialect Matters](https://arxiv.org/abs/2601.04373), [Vividh-ASR](https://arxiv.org/abs/2605.13087) | Named dialect and realistic Indic recording slices | Do not pool all Indic conditions into one support claim |
| [Next-Turn](https://arxiv.org/abs/2606.18094) | Future conversational timing research | Later than reliable dictation |
| [Kev model card](https://github.com/jaredpalmer/kev/blob/main/docs/model-cards/kev-0.8b.md) | Typed prefill-only choices, isolated questions, explicit evaluation | English/OOD limits; not an acoustic/visual verifier or selected dependency |
| [Missing-knowledge audit](https://arxiv.org/abs/2610.01006) | Confidence and evidence sufficiency can diverge | Test absent/contradictory evidence; no universal confidence certificate |
| [Option-set audit](https://arxiv.org/abs/2610.16655) | Distractors can change relative choice preferences | Scores are option-conditional; independent yes/no is not a free fix |
| [Ordinal-scale audit](https://arxiv.org/abs/2609.38827) | Fine score scales can collapse to a few levels | Test scale use, class errors and calibration separately |

No claim is made that these ideas are unimplemented elsewhere. Several have published code or evaluated prototypes. No reference grants permission to import implementations, model outputs or labels. Any open-weight experiment needs separate approval and lineage.

## 4. Five lanes and the controls they require

| Lane | First control and isolated change | Required evidence |
|---|---|---|
| Compact execution | Working float control -> profiled INT8 -> optional packed INT4 | Download, resident weights, scratch/activation/state peaks, kernel expansion and cold/warm costs |
| Precision-aware training | Same architecture/data with PTQ versus separately controlled QAT | Critical errors and calibration as well as WER; training memory is a separate budget |
| Bounded streaming | Fixed-depth model, bounded input/cache/queues and declared lookahead | Memory over long paced sessions, resets, omissions/repeats and p95 stalls |
| Selective repair | Cheap-only, always-extra and learned/deterministic selective controls | Risk/coverage, candidate coverage, repair harm and all gate/beam/replay costs |
| Indic fidelity | Speaker/session-separated Hindi, Indian English and Hinglish | Names, numbers, units, negation, script/rendering and real microphone conditions |

Count the critical-span detector's own errors and overhead. Confident critical outputs may still be wrong; include an evaluation-only audit of non-escalated spans. Extra specialist residency is not reduced merely because few spans invoke it.

Neither a weighted objective with unspecified units nor one ECE target should replace separate resource/safety constraints and a measured frontier. Choose device budgets before runs. Percentage improvements and model-size ranges are proposed targets, not established feasibility.

## 5. Shruti-Hard-HI-EN proposal

This is a benchmark design name, not an existing released dataset. Build eligible, independently human-labelled real recordings after consent and the owned baseline exist.

Store source/retention identity, literal transcript, permitted written forms, critical spans/types, forbidden substitutions, language/script spans, speaker/session/microphone conditions, context available before decoding, and annotation uncertainty. A mechanics pilot cannot establish population accuracy.

Include read/spontaneous speech, Indian names, lakh/crore/rupees, technical words, IDs/cell references, negation, code switching, clipping/noise/reverberation/background speakers, pauses/self-correction, silence/music and long sessions. Add correct/irrelevant/confusable/contradictory vocabulary and missing-correct-candidate cases.

Separate fitting, calibration, development and sealed evaluation; keep related recordings, chunks and speakers/sessions grouped as appropriate. Synthetic examples may test mechanics but cannot replace the real final test set. Never reveal the intended final transcript to a deployed selector.

## 6. Chronological work

| Card | Dependency and deliverable | Promotion/stop rule |
|---|---|---|
| SHR-DEC-CONTRACT-01 | Design-only request/observation/policy fixtures; may accompany Zero | Invalid/stale/unavailable/unsupported evidence stays explicit; no executable schema claimed yet |
| SHR-EVID-02 / SHR-STREAM-BASE-01 | Zero unseen-audio evaluation, then fixed bounded Tiny | Real causal/transcript-state and local memory controls before adaptive comparisons |
| ASR-MEM-01 | Profile the working control, isolate INT8 | Do not start custom kernels from download-size headlines |
| SHR-GATE-01 / SHR-REPAIR-01 | Fixed candidates and independently labelled outcomes; simple head versus heuristic | Cheap/always-extra/selective comparison at matched risk or budget; include repair harm and abstention |
| SHR-DEC-CAL-01 | Working gate, separate calibration/test and frozen candidate policy | Language/precision/candidate-order/evidence-sufficiency stress; no one universal temperature |
| SHR-JEV-EXP-01 | Separate later natural-language decision research | Task-specific heads first; held-out task-family transfer and full device cost must justify shared weights |
| Bolio product slice | A usable runtime and revisioned transcript contract | Safe preview, focus/permission checks, cancellation, single insertion, recovery and undo |

All cards are planned and unrun. Contract mechanics and optional research must not block the first usable ASR integration. No data collection, downloads, training or benchmarks are authorized by a plan.

A small acoustic gate is not a general zero-shot question model. Kev is an architecture/evaluation reference; using its weights or teacher outputs is not automatically permitted. Its 0.8B model card reports English scope and materially weaker out-of-domain behavior. A particular published 8k-state M5 configuration used about 5.3 GB process footprint; this is not a short-span benchmark or our laptop result.

Use the RTX 2060 for scoped learning where measured fit permits. Resumable Colab can support separately approved larger work; record actual GPU/software, data permissions and cumulative budgets. A cloud run cannot prove Mac/CPU/LibreOffice readiness.

## 7. Bolio and LibreOffice behavior

```text
audio -> bounded recognition -> provisional/stable display
      -> optional acoustic repair -> preserved literal transcript
      -> typed rendering/formatting proposal -> safe insertion or explicit action
```

Formatting, spoken-number rendering, recognition correction, rewriting and application actions are different operations. Even punctuation can change meaning; evaluate rather than assume it harmless.

Retain source-span/revision links and reversible history for every applied transformation. Rewriting is an explicit user mode. A clear-looking formatted response, high score or typed cell address is not permission to send, edit or execute.

Check destination identity/focus again before insertion, preserve cancellation semantics and avoid duplicate pastes. Clipboard fallback and native LibreOffice preview/application/undo are distinct capabilities. App-collected screen/document context is separately consented and cannot overrule contradictory speech.

Keep model quality and product quality separate: correction time, actual insertion fidelity, permission recovery, session interruption/recovery, deletion behavior and real battery/thermal measurements matter. Offline core processing, optional cloud paths, analytics, model downloads and cross-device sync need distinct capability/privacy declarations.

## 8. Ownership and claims

Study ideas and independently implement the needed behavior. Source-visible code, permissive code licensing and open weights are different facts. Public benchmark figures do not approve artifacts or establish our results.

The project does not adopt any listed app, recognizer implementation, normalizer, aligner, decision engine, SDK, generated labels or teacher outputs. Approved open weights require explicit role/version/licence/provenance. Corrections remain local history by default, not automatic global training data.

No novelty, superiority, universal device support, calibrated-risk guarantee, moat or funding outcome is established. ASR remains first; TTS, meetings, full-duplex and a general Jev-like model remain separately gated later experiments.
