# Pocket TTS and Gradium Phonon: Future Owned TTS Research

**Reviewed:** 2026-10-20  
**Status:** Source assessment and proposed experiments only. No model approval, implementation, download, benchmark or training run.  
**Priority:** ASR first. Zero/Tiny/Small/Core remain the ASR family.

## 1. Decision and boundaries

Pocket TTS and Gradium Phonon are useful references for compact speech generation, data preparation and native execution. They do not establish that Shruti has a synthesizer or can train one on a 6 GB GPU.

Shruti will independently specify and implement its components. Bolio is the cross-device consuming product; LibreOffice read-aloud is a possible later integration. aKriti may supply selected, verified document text, but document authority and application edits remain outside the speech model.

Read alongside [the future TTS plan](TTS_NORMALIZATION_AND_SMALL_MODEL_RESEARCH_PLAN.md), [owned CTC alignment](CTC_FORCED_ALIGNMENT_PLAN.md), [Voxtral research](VOXTRAL_3_STREAMING_RESEARCH.md), [ownership rules](OWNERSHIP_AND_LICENSING.md) and [resumable Colab workflow](COLAB_RESUMABLE_EXPERIMENT_WORKFLOW.md).

## 2. Source observations and limits

| Reference | Source-described capability | Lesson and boundary |
|---|---|---|
| Pocket TTS | CPU-oriented streaming synthesis with public training recipes | Count the complete generation path; publisher performance is not a Shruti measurement |
| Pocket small English variants | Current README lists 18.2M, 6.9M and 1.9M parameters, decoder included | Useful experiment scales, not independently counted artifacts or chosen Shruti sizes |
| Pocket training documentation | From-scratch, language adaptation, fine-tuning, depth distillation and drifting configurations | Training objective, data preparation and runtime are separate choices |
| Gradium Phonon / xn-ptts | Native Rust inference with 31M/40M families and five Western languages described in its runtime README | Study execution boundaries, not an assumed Indic training recipe |
| Community Hindi/Indic Pocket derivatives | Language-specific adaptation and distillation | Community coverage is not official support or approval to adopt an artifact |

Pocket's native Rust binaries are described as based on xn-ptts. These references have shared implementation lineage; do not count them as independent replications of every claim. Native and Python paths need not generate bit-identical noise.

**Name collision:** Gradium Phonon is TTS. Fermion Phonon-2 is ASR. Never transfer licenses, architecture or benchmarks between them.

The repository READMEs and Pocket training documentation support this review. Direct retrieval of the Gradium landing page and model card was unavailable; precise launch benchmarks, download sizes, data provenance and training claims from the supplied reports are not independently confirmed here. No runtime, demo, network behavior or device result was tested.

### Indic lesson

The community Hindi card describes a roughly 109.5M-parameter derivative and a reported INT8 process peak substantially larger than its checkpoint download. Its punctuation, code-switching, rare-name/number and consumer-device coverage remain important evaluation gaps.

Start with one declared locale and Hindi/English fixtures, not all-Indic coverage. Separate intelligibility, exact content, pronunciation and naturalness. Transcribing synthetic audio with ASR is a diagnostic proxy, not a sufficient listening study.

## 3. Architecture ideas to specify independently

CALM motivates a contextual autoregressive backbone, a small conditional continuous-latent generator and an audio decoder. Continuous latents avoid discrete quantization, not all compression or reconstruction error. One generation step per frame is not one operation for an entire utterance.

    Original text and source spans
        -> locale and pronunciation plan
        -> contextual acoustic representation
        -> conditional latent generator
        -> audio decoder
        -> bounded waveform queue
        -> Bolio / LibreOffice playback

| Concept | Owned exercise | Required accounting |
|---|---|---|
| Continuous latents | Reconstruction/generation over eligible audio | Reconstruction error and complete decoder cost |
| Autoregressive context | Explicit retained state and EOS behavior | Cache growth, long-text drift, omissions and repetition |
| Conditional sampler | One changed setting against a float control | Actual function evaluations, first audio, RTF and quality |
| Native execution | Tensor layouts, precision, state ownership and threading | Operator coverage, parity and peak memory |
| Playback lifecycle | Generation cancellation versus queued audio cancellation | Stop latency, stale-session audio and chunk continuity |

Flow matching, diffusion-like sampling and drifting remain optional research objectives, not locked architecture. Do not copy a TTS latent-frame cadence into ASR. Represented audio duration, compute time, queueing and playback delay are different.

## 4. Ownership and artifact licensing

Repository declarations are not a complete artifact audit:

- Pocket code is declared MIT; its main weight card describes CC BY 4.0 and access/use conditions. Inspect each checkpoint and voice separately.
- xn-ptts code declares MIT OR Apache-2.0. Its README describes 31M weights as Apache-2.0 and 40M/multilingual weights as CC BY-NC 4.0, pending exact artifact review.
- Codec weights, voices, training audio, community derivatives and inherited checkpoints can have different terms. Non-commercial weights are not a default commercial Bolio backend.

Only separately approved open weights may enter as external model artifacts, with exact hash, role, license and lineage. Do not import model code, processors, aligners, external engines, codec implementations, voice assets, synthetic labels, teacher outputs or verifier decisions.

Ordinary numerical/tensor/audio primitives remain plumbing. An architecture description is not permission to port its implementation. Approval of an acoustic checkpoint does not approve its codec, voice or tokenizer artifacts.

## 5. Training feasibility and Colab

Pocket's training documentation expects word-aligned audio/transcript pairs and describes an external alignment route. Shruti will investigate [its own CTC alignment](CTC_FORCED_ALIGNMENT_PLAN.md), not adopt that aligner or its generated labels.

The documented consumer-GPU recipe is around 16 GB with microbatching/accumulation; the larger batch example is around 56 GB. These are recipe-specific examples, not universal lower bounds, and do not establish RTX 2060 6 GB feasibility.

A small inference model still needs gradients, optimizer state, activations and possibly a resident teacher/decoder during training. Distillation is a successful reference route, not a mandatory prerequisite for every small model. A language/tokenizer change alters the input interface, not just a language label.

For a separately authorized experiment:

1. Freeze the learning question, eligible data, float control and total budget.
2. Estimate and then measure all simultaneously resident components.
3. Use local compute or an actually assigned Colab device only if the configuration fits. Colab availability is not guaranteed.
4. Reuse immutable checkpoint generations, complete-state resumes and cumulative accounting from the existing workflow.
5. Distinguish an inference/EMA export from model/optimizer/scheduler/RNG/data-position state needed for training continuation.
6. Confirm cloud permissions independently of local-use permissions before uploading recordings or voices.

No training allocation, model download or recording upload is authorized by this document.

## 6. Owned alignment bridge

    Eligible recording + independently supplied transcript
        -> owned frontend and CTC emissions
        -> owned constrained alignment
        -> provisional source-sample timings and mismatch flags
        -> independent review and explicit eligibility
        -> optional later TTS segment manifest

Alignment asks where supplied text could fit. It does not prove those words were spoken. OCR text, same-model ASR output or a fluent rewrite cannot become independent ground truth through alignment.

ASR round-trips over synthetic audio remain diagnostic, not training-transcript generators. Derived timing proposals and their review history must remain visible in any later eligible dataset.

## 7. Chronology and experiment cards

| Order | Work | Exit boundary |
|---|---|---|
| 1 | Zero PCM/features/CTC and unseen-audio gates | Recognition remains the first deliverable |
| 2 | Fixed bounded Tiny streaming; separate pronunciation fixtures | Alignment/TTS do not block Tiny |
| 3 | Optional owned known-text alignment | Independent text, timing review and mismatch false-accept evaluation |
| 4 | Authorized single-locale voice preparation | Consent, provenance, grouped splits and accepted segments |
| 5 | Small owned synthesis/reconstruction float control | Separate acoustic/decoder budgets and held-out evaluation |
| 6 | One objective, sampler, precision or optional distillation change | Equal-budget comparison without inherited claims |
| 7 | Optional native/browser/GPU packaging | Parity, cancellation and complete deployment footprint |

These extend the existing TTS-NORM-01, TTS-EVAL-01, TTS-SYN-01 and TTS-RUN-01 cards:

| Proposed card | Controlled question | Minimum evidence |
|---|---|---|
| TTS-LATENT-01 | Can a small owned latent control meet a declared intelligibility budget? | Held-out content/listening plus complete component memory and latency |
| TTS-OBJECTIVE-01 | Does one alternate sampler/objective improve quality versus work? | Fixed data/texts/budgets and actual evaluations per audio second |
| TTS-DISTILL-01 | Does an optional owned teacher/student beat a direct small control? | Eligible teacher material and total training cost, not student bytes alone |

All are planned and unrun. Internal teacher material, if ever authorized, must come from an owned Shruti teacher under eligible data/weight contracts. No outside teacher outputs are permitted.

## 8. Primary reference map

- [Pocket repository and variants](https://github.com/kyutai-labs/pocket-tts).
- [Pocket training and segmentation recipes](https://github.com/kyutai-labs/pocket-tts/blob/main/training/README.md).
- [Pocket main model card](https://huggingface.co/kyutai/pocket-tts).
- [CALM paper](https://arxiv.org/abs/2509.06926).
- [Pocket drifting announcement](https://kyutai.org/blog/2026-09-28-pocket-tts-drifting/).
- [Native xn-ptts runtime and license descriptions](https://github.com/gradium-ai/xn-ptts).
- [Gradium Phonon](https://gradium.ai/phonon) and [31M English card](https://huggingface.co/gradium/phonon-31m-en): direct retrieval unavailable during review.
- [Community Hindi derivative](https://huggingface.co/saryps-labs/pocket-tts-hindi).
- [Community multilingual derivative](https://huggingface.co/Thanushttk/pocket-tts-multilingual).

Supplied reports are research leads. Preserve exact source revisions and artifact terms before any approval.
