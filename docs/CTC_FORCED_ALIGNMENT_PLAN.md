# Owned CTC Forced Alignment: Known Text to Reviewed Audio Spans

**Date:** 2026-10-20  
**Status:** Proposed specification and learning plan; no implementation, aligned dataset or benchmark.  
**Priority:** ASR first. Real-audio alignment follows the owned recognizer's unseen-audio gate and does not block Tiny.

## 1. Purpose and non-goals

Build an owned known-text alignment path using Shruti's frontend, CTC checkpoint, vocabulary and dynamic programming. Its output is a derived timing proposal, not a newly recognized or verified transcript.

Later uses may include reviewed segmentation, audio navigation and TTS data preparation. Product highlighting and streaming timestamps need separate evaluation. This document does not migrate [ShrutiTranscript](TRANSCRIPT_SPEC.md).

Do not adopt external aligners, processors, generated transcripts/timestamps, teacher outputs or verifier decisions. Separately approved weights and ordinary numerical/audio primitives remain governed by [ownership rules](OWNERSHIP_AND_LICENSING.md).

## 2. Four distinct decisions

| Operation | Inputs | Meaning of output |
|---|---|---|
| ASR | Audio and declared context | Hypothesis about spoken content |
| Forced alignment | Audio and supplied target units | Conditional path/timing proposal |
| Content verification | Independent evidence and review protocol | Decision about whether supplied words match audio |
| Training eligibility | Rights, provenance, splits, review and experiment policy | Permission for a specific use/run |

A feasible path, high score or agreement with the same recognizer is not proof of correct text. Wrong words can be forced onto audio.

aKriti-extracted text is not independent ground truth merely because it came from a document. Retain derivation, confirmation and alternatives. Never replace names, amounts, units or negation to improve alignment.

## 3. Pipeline and input contract

    Versioned eligible audio + independently supplied text
        -> source/channel/sample validation
        -> owned text mapping and acoustic frontend
        -> owned CTC emissions with declared context
        -> constrained log-space path search
        -> frame-to-source-sample transform
        -> provisional intervals, coverage and mismatch flags
        -> independent review / rejection / correction
        -> optional eligible segment manifest

Corrections create new source revisions and new alignments, not overwrites of original or rejected evidence.

- Preserve audio hash/revision, rate/count, channel and crop origin.
- Preserve transcript hash/revision, provenance, offset convention, language/locale and review state.
- Declare vocabulary, blank ID, unknown-unit behavior and normalization/spoken-form mapping.
- Unfamiliar words need not be unsupported if their constituent units are supported.
- Do not silently strip matras, nukta, combining marks or units, or romanize text to obtain a path.
- Dates/numbers with multiple possible spoken forms require an explicit reviewed representation; alignment must not guess the intended reading.

Bytes, code points, grapheme clusters, tokenizer units and acoustic frames are different coordinates. BPE units may span word boundaries or multiple characters; token timing alone does not establish character/word precision.

## 4. Maximum-path specification

Let T be emission frames, U target units and b the actual CTC blank. Insert blanks around/between target units to form z with S = 2U + 1 states.

    score[t,s] = logp[t,z[s]] + max(score[t-1,p])

Allowed predecessors are s, s-1, and s-2 only when the destination is nonblank and differs from z[s-2]. Initialize only the first blank and first target at frame zero; unreachable states remain negative infinity. End at the final target or trailing blank, then backtrack with a declared deterministic tie policy.

Adjacent identical targets require a separating blank. If R counts adjacent identical target pairs, T < U + R is infeasible. Never penalize legitimate repeated text to force a fit.

Handle empty targets and zero-frame inputs explicitly. Maximum-path Viterbi is not the CTC sum-over-path objective, and neither is calibrated content correctness.

## 5. Timing geometry

Retain both emission-frame bounds and original-source sample intervals, with declared interval conventions.

The transform must include source crop/channel, resampling and rounding/filter delay, feature window/hop/centering/padding, encoder stride/receptive field/lookahead, and any segmentation discontinuities.

Do not simply scale frame index by total duration/frame count. Use constructed time anchors and independently reviewed speech boundaries. CTC label spikes are not automatically phoneme onsets, and blank is not proof of silence.

Define blank-run allocation and ambiguous boundaries explicitly. Require monotonic, bounded intervals but permit unavailable timing. Flag clipped edges, missing spans, overlap and unreliable token-to-word aggregation.

Offline full-utterance context does not establish causal streaming latency. The supplied transcript is privileged information unavailable to an unconstrained live recognizer.

## 6. Failure and mismatch behavior

| Condition | Required behavior |
|---|---|
| Unsupported unit or incompatible vocabulary/blank | Explicit configuration/coverage error |
| Non-finite emissions, insufficient frames or unreachable terminal | Failed alignment, not fabricated zero-duration spans |
| Wrong but feasible supplied text | Provisional result requiring review; score cannot certify words |
| Silence/noise/overlap/unsupported language | Unknown/review/reject under a separately calibrated policy |
| Clipping or missing speech | Visible uncertainty and coverage gaps |
| Audio/text/model/config revision | Invalidate cache and produce a new artifact |

Same-model greedy disagreement is diagnostic, not an independent verifier. Scores, margins, blank occupancy and coverage need calibration on both matching and mismatched recordings.

Audit accepted cases too. Report mismatch false acceptance, critical-word errors and coverage/abstention together. Do not reject all cases and call the system accurate, or treat an arbitrary minimum duration as proof of truth.

## 7. Proposed derived artifact groups

Field names are not locked; specify the contract before implementation.

| Group | Required information |
|---|---|
| Audio | Hash/revision, rate/count/channel, interval and lineage |
| Text | Hash/revision, provenance, offsets, units and normalization/source mapping |
| Model | Checkpoint, weight lineage, vocabulary/blank, frontend and context |
| Algorithm | Config hash, topology/tie version and frame/sample transform |
| Timings | Token/span frames, source samples, coverage and ambiguity |
| Diagnostics | Score definitions, mismatch indicators and failure reasons |
| Review | Provisional/reviewed/rejected/superseded status, reviewer basis and revisions |
| Eligibility | License/consent, allowed purposes and separate cloud/training permissions |
| Execution | Code/environment/backend, time, peak memory and cache identity |

Machine-produced timings are not human reference annotations, even when a later segment is accepted.

## 8. Memory, caching and segmentation

Rolling score rows cost O(S), but naive backpointers cost O(TS). Count emissions, acoustic activations, source audio and traceback too. Reusing score rows does not establish constant-memory long-form alignment.

Start with bounded clips. Chunking/recomputed traceback are separate time/memory experiments; chunking also changes context and transcript assignment. Preserve global sample origins and boundary uncertainty.

Cache keys cover audio/crop, transcript/normalization, frontend, checkpoint, vocabulary/blank, context and alignment config. A cache hit does not bypass review.

Keep all derived crops/revisions of a recording in one partition; group speakers/sessions/near-duplicates as required. Separate fitting, threshold calibration and final evaluation.

Later TTS segments require independently supplied eligible text, accepted timing/content review and a manifest. No automatic promotion of unknown/rejected spans, external pseudo-labels or same-model ASR transcripts.

## 9. Chronological gates

| Stage | Prerequisite | Exit artifact |
|---|---|---|
| A0: toy mechanics | CTC familiarity; no trained recognizer needed | Independently constructed valid/invalid paths, repeats, ties and failures |
| A1: recognizer bridge | Zero unseen-audio baseline | Reproducible owned emissions and sample transforms on bounded clips |
| A2: real review | Independent text and eligible evaluation audio | Boundary errors, coverage, mismatch false acceptance and critical-word slices |
| A3: segmentation/cache | A2 protocol and explicit artifact schema | Segment manifest, grouping/invalidation and peak-memory report |
| A4: optional TTS use | Separate TTS/data/voice/compute approval | Traceable reviewed segments in one bounded later experiment |

A0 may follow CTC fundamentals. A1-A4 are optional and must not block Tiny's fixed streaming baseline.

## 10. Planned cards and metrics

| Card | Question | Minimum evidence |
|---|---|---|
| ALIGN-CTC-01 | Are topology, traceback and sample mapping correct on constructed cases? | Expected paths; blanks/repeats, ties, empty/invalid inputs and coordinate fixtures |
| ALIGN-CTC-02 | Are timings useful, and how often is incorrect supplied text accepted? | Independent references, median/p95 boundary error, coverage and mismatch/critical-word errors |
| ALIGN-CTC-03 | Does bounded segmentation preserve provenance and budgets? | Split controls, cache invalidation, interrupted-work recovery and complete peak memory |

Include Hindi/English code switching, combining marks, names, values/units, negation, accents, laptop microphones, silence, overlap and clipping. Keep ambiguous/unavailable boundaries visible when reporting timing metrics.

All cards are planned and unrun. Training and Colab execution require separate authorization and [the existing workflow](COLAB_RESUMABLE_EXPERIMENT_WORKFLOW.md).

## 11. Learning and primary references

Learn log-space probability, CTC topology, constrained dynamic programming, maximum path versus path sum, traceback, sample transforms, calibration, provenance and split-safe preparation.

- [Original CTC paper](https://www.cs.toronto.edu/~graves/icml_2006.pdf): sequence objective/topology.
- [PyTorch conceptual alignment tutorial](https://docs.pytorch.org/audio/stable/tutorials/forced_alignment_tutorial.html): reference only, not adoption of its model, processor, aligner or outputs.
- [Pocket training preparation](https://github.com/kyutai-labs/pocket-tts/blob/main/training/README.md): motivation for later aligned segmentation, not permission to adopt its external route.

This is an owned proposed specification, not a claim of a novel alignment algorithm or reproduced implementation.
