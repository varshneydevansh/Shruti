# Shruti Tiny Chronological Plan

> 2026-10-22: [shared contract](../docs/SHARED_DECISION_CONTRACT_V0.md) and [dictation research](../docs/LOCAL_DICTATION_AND_TYPED_DECISION_RESEARCH.md) add planned observation/policy fixtures, not a general model or merged visual/acoustic verifier. The fixed streaming baseline remains first.

## Phase 1: establish the baseline

- Freeze a working Zero evaluation set.
- Declare speaker/session-separated unseen Hindi/English/Hinglish and non-speech slices, including names/numbers and microphone/noise conditions.
- Select one fixed-depth Tiny control under a declared size/latency budget; no architecture is selected by this plan.
- Preserve the same preprocessing and transcript contracts where possible.

Current ordering, 2026-10-20: fixed streaming and transcript-state measurements in Phases 2-3 precede product-facing shared-depth, auxiliary-loss, adaptive-exit and diffusion comparisons. Offline learning ablations may proceed earlier, but cannot establish streaming readiness. Follow [the corrected research plan](../docs/SELECTIVE_REFINEMENT_AND_DIFFUSION_RESEARCH_PLAN.md) and [the resumable Colab workflow](../docs/COLAB_RESUMABLE_EXPERIMENT_WORKFLOW.md).

## Phase 2: streaming encoder

- implement chunked features;
- bounded left context;
- declared right lookahead and normalization that cannot inspect future utterance statistics;
- cache reset and end-of-utterance behavior;
- incremental versus batch-reference equivalence under the same causal/chunk-context policy, not unrestricted bidirectional context.

Gate: planned SHR-STREAM-BASE-01 must demonstrate bounded state, declared context and correct offsets/reset behavior before adaptive chunk depth is considered. No such test is executed by this documentation change.

## Phase 3: live transcription

- microphone capture;
- VAD;
- provisional, stable-for-display and committed text, with stability separate from confidence and explicit schema-version handling;
- cancellation and visible recording state.

Gate: measure onset-to-first-useful-partial, partial churn, commit and endpoint delays, p50/p95 chunk cost, silence false text and sustained-session memory. A compute exit is not transcript commitment; future corrections retain history. Colab GPU throughput cannot substitute for local paced-audio/application measurements.

## Phase 4: device optimization

- profile CPU/GPU;
- export ONNX;
- FP16/INT8 experiments;
- static-shape and dynamic-shape comparison;
- package-size measurement.

Colab is optional training/ablation compute, not the local benchmark machine. Capture actual hardware, complete optimizer-boundary checkpoints, data/RNG/sampler progress and cumulative budgets; distinguish a compatible continuation from a hardware-change child run. No paid allocation or execution is authorized here.

Follow [ASR-MEM-01](../docs/ASR_MEMORY_EXPERIMENT_PLAN.md) for the matched baseline, memory accounting, fixed evaluation slices, and INT8 acceptance gate. Carry its measurements into live dictation: first partial from speech onset, stable commit latency, automatic endpointing, and bounded state over sustained sessions. Do not infer streaming performance from fast audio-file processing.

Lower-bit execution is a later ablation. A compact download that expands into a dense encoder must declare that expansion and its actual RAM/VRAM cost.

### Phase 4.1: compact architecture ablations

- compare fixed distinct blocks against consecutive shared-block applications, then add intermediate CTC as a separate change; do not treat B1/B1/B2/B2 as B1/B2/B1/B2;
- auxiliary supervision does not prove safe exits; measure confidently wrong early exits and cache/state transitions separately;
- compare the owned acoustic frontend against a lightweight projection only after the Tiny baseline passes;
- measure per-layer embedding capacity only under the same parameter/storage budget;
- compare bounded local attention against the existing streaming encoder;
- reject any design that improves short clips but breaks cache bounds, partial stability, timestamps, or sustained real-time performance.

### Phase 4.2: optional acoustic decision experiments

- Reuse SHR-GATE-01/SHR-REPAIR-01 on a fixed owned control; deterministic/logistic/small-MLP heads precede larger models.
- SHR-DEC-CONTRACT-01 binds evidence/candidate identity and unsupported/stale/unavailable outcomes; earlier design fixtures do not imply an executable schema.
- SHR-DEC-CAL-01 separates fit/calibration/sealed data and stresses missing audio, wrong context, absent candidates, option changes and precision/language shifts.
- Compare cheap-only, always-extra and selective work at matched risk or budget, including beam/head/replay/loading and confident non-escalated errors.
- Preserve literal evidence and explicit transformations. Stable preview, depth exit, alignment and repeated agreement are not acoustic truth or permissions.
- SHR-JEV-EXP-01 stays a later independent natural-language decision lane; no shared visual/acoustic backbone or size is selected.

All are planned and unrun. Optional gates are not prerequisites for first usable dictation.

## Phase 5: first integrations

Optional SHR-REPAIR-01 compares no second pass with bounded beam/reranking and owned acoustic rereading before SHR-DIFF-01 considers masked/diffusion repair. Measure candidate coverage and non-escalated errors. Retain a bounded, consented audio horizon; if evidence is unavailable, preserve uncertainty rather than fabricate. These experiments are not prerequisites for the first usable dictation integration.

Before deployment promotion, optionally run [ASR-COMP-01](../docs/PARAKEET_REDUX_COMPRESSION_RESEARCH.md) after the baseline and INT8 measurements exist. Ternary training and packed execution are experiments, not prerequisites for the first usable Tiny model. Keep streaming, noise, code-switch, names/numbers and confidence gates intact.

- Bolio local runtime adapter;
- LibreOffice dictation preview;
- text/Markdown export.

## Promotion gate

Tiny must process speech faster than real time on at least one declared local target, stay within its memory/package budget, and remain within the declared CER/WER gap from the offline baseline.
