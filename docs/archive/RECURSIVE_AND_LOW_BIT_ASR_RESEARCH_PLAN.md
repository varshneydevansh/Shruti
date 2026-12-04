# Recursive and Low-Bit ASR Research Plan

Recorded: 2026-10-14.
Status: planned, not run. No student architecture, checkpoint, model weights, controller, runtime, accuracy improvement, latency result or novelty claim is established here.

This extends `ASR_MEMORY_EXPERIMENT_PLAN.md` and `RUNTIME_SYSTEMS_PLAN.md`; it does not replace Zero's PCM/features/CTC learning sequence or ASR-MEM-01's floating-point/INT8 comparison.

## 1. Research objective and ownership

Can a small owned acoustic model reuse weights across depth, retain useful Hindi/English/Hinglish recognition, and allocate extra computation without violating a measured streaming latency and memory budget?

Shruti owns acoustic recognition and transcript state. Bolio remains a cross-device application above Shruti, not a browser-extension-only product. LibreOffice consumes explicit transcript/action artifacts; Vinti is a separate downstream document product, not the speech engine.

Public research is input to independent implementation. No external ASR service, processor, runtime, generated-label pipeline, model-derived teacher output or verifier is adopted by this plan. Approved open weights, if genuinely needed, require compatible licenses and an explicit lineage/role manifest. An owned internal mentor is a separate approved training design, not permission to use arbitrary external systems as teachers.

## 2. The five research lanes stay intact

| Existing lane | Recursive/compression extension | Required evidence |
|---|---|---|
| Compact weights during execution | Weight sharing, low-rank/binary factors, tiled unpacking | Unique versus serialized weights, actual resident representation, runtime copies |
| Train for intended precision | Depth-aware calibration and QAT after ordinary baselines | Accuracy and confidence at each allowed depth/precision |
| Bounded activations and state | Per-logical-pass state ownership and bounded escalation | Correct chunk transitions, reset/replay, session memory plateau |
| Spend compute on uncertain speech | Supervised exits and marginal-benefit stopping | False exits, false commits, additional-depth benefit, p95 deadline |
| Relevant Indic accuracy/data | Code-switch, names, numbers, native scripts and microphones | Per-slice verified errors and unsupported-language declarations |

Recursion is a model option within these lanes, not a sixth product or a replacement for a working baseline. TTS, diarization, meeting intelligence and full duplex remain separately gated later work.

## 3. Sources and what they establish

### Oruk: announcement, not a reproducible model baseline

Sources: <https://x.com/nrol_ling/status/2108951439909269739>, <https://oruk.ai/research>.

The user-supplied October 10 announcement describes a 153M student, an encoder block repeated 24 times and a decoder block repeated 28 times, distilled from Qwen3-ASR-1.7B on about 12,000 hours of English. It explicitly makes no speed claim and says accuracy results will follow. X was not accessible during the source check; the accessible research index did not provide a technical report or accuracy table for this particular student. Treat all student-specific counts and design details as announcement-level evidence, not reproduced results.

Teacher source: <https://huggingface.co/Qwen/Qwen3-ASR-1.7B/blob/main/config.json>.

The configured dense text embedding has 151,936 rows and width 2,048: 311,164,928 parameters before other components. A 153M total student cannot retain that embedding unchanged. The student must change or compress this representation or other architecture details; we do not know which. Do not attribute every parameter saving to layer reuse alone, assume the same vocabulary/languages, or infer identical FLOPs from the announcement.

No Oruk student weights or Qwen mentor have been approved by this document. A small recurrence experiment does not require reproducing a large-teacher distillation run.

### LARM: depth-conditioned CTC refinement

Sources: <https://arxiv.org/html/2606.04678v1>, <https://github.com/idiap/LARM>.

LARM uses shared encoder blocks, sparse CTC checkpoints, depth conditioning and delayed posterior feedback. It supplies useful intermediate predictions but currently chooses fixed loop budgets, not a learned input-dependent halting policy. LibriSpeech results are not proof of low-latency streaming, Indic performance or energy savings.

Its 960-hour comparison illustrates the compute distinction:

| Model | Reported parameters | Block applications | Greedy WER clean / other |
|---|---:|---:|---:|
| 16 independent blocks | 28.9M | 16 | 4.79 / 13.26 |
| 4 shared blocks, 12 loops | 7.7M | 48 | 4.59 / 11.75 |
| 48 independent blocks | 85.7M | 48 | 3.87 / 10.58 |

The small looped system outperforms the 16-block model while applying more blocks. This is evidence for parameter efficiency, not an equal-compute superiority claim or a Shruti result.

### Latent-recursive and group-specialized depth

Sources: <https://arxiv.org/html/2606.09357v1>, <https://ojs.aaai.org/index.php/AAAI/article/view/40386>.

The latent-recursive study preserves unique prelude/coda layers around shared computation and reports substantially reduced encoder parameters with close recognition results. Its reported counts exclude the decoder, which remains part of the system. It also finds over-refinement and does not establish an automatic inference stopping rule.

BiCycle motivates separating phonetic and linguistic depth groups rather than forcing every conceptual layer to perform the same role. The independent Shruti experiment should compare partial sharing, boundary layers and depth conditioning, not assume that one universally shared block is optimal.

### Stopping policy has prior art

Source: <https://www.isca-archive.org/interspeech_2024/yoon24_interspeech.html>.

HuBERT-EE already studies confidence-based early exits for ASR. Entropy/margin-based stopping and intermediate CTC heads are not new simply because we use them. Cross-recursion stability plus Indic streaming is a proposed combination requiring a broader prior-art review and experiments before any novelty claim.

### Low-bit speech references

Sources:

- <https://www.isca-archive.org/interspeech_2025/li25_interspeech.html>
- <https://www.isca-archive.org/interspeech_2026/yeo26_interspeech.html>
- <https://www.isca-archive.org/interspeech_2026/jeon26c_interspeech.html>
- <https://arxiv.org/html/2506.13771v5>
- <https://proceedings.mlr.press/v306/lee26y.html>

One-bit Conformer research motivates precision co-training and learned scales. LittleASR already combines sensitivity-aware mixed precision and variable-rank binary decomposition below one effective bit on selected layers. DiffAQ motivates calibration around acoustic transitions rather than dominated static/padded frames. These are references, not imported code, weights or benchmark claims for Indic speech.

LittleBit and LittleBit-2 motivate changed matrix representation and latent geometry alignment. They do not establish our ASR accuracy, streaming memory or CPU speed. Effective bits per original weight, serialized package size and resident memory are separate quantities. The released Samsung source is not a commercially permissive product dependency.

## 4. Training fit versus deployment efficiency

Source: <https://github.com/MakazhanAlpamys/Soup/blob/main/docs/performance-and-quantization.md>.

Frozen-layer streaming can move a base between host RAM/storage and GPU buffers while adapter parameters train. Frozen weights are still required to propagate gradients. Host memory, transfers and activations remain costs; QLoRA on a frozen quantized base is not QAT of our owned model.

The documented generic boolean QAT option did not implement genuine QAT. Other experimental routes have specific topology/hardware constraints. Source quality and available settings must be traced to working behaviour, not inferred from a configuration name.

Soup's ASR trainer is Whisper-specific and is not this project's recipe: <https://github.com/MakazhanAlpamys/Soup/blob/main/docs/training.md>.

Its headline benchmark requires attention to repaired-code records and stale documentation: <https://github.com/MakazhanAlpamys/Soup/issues/1207>.

Treat it as engineering reference only. First learn a small explicit training loop, frozen-parameter gradient flow, checkpointing and memory accounting. Do not build a broad training-framework clone before an owned model works.

## 5. Essential distinctions

```text
fewer unique weights != fewer arithmetic operations
fewer weights != fewer recurrent activations during training
shared layer parameters != shared streaming history at every depth
stable prediction != correct prediction
depth exit != transcript commitment
more loops != more observed acoustic evidence
packed storage != packed execution
```

A shared parameter receives summed gradient contributions from its uses before the optimizer update. This is not permission to update the parameter separately between passes. Checkpointing can trade recomputation for training memory but does not eliminate the work.

Raw framewise CTC distributions can shift their alignment between passes. A change in spikes can make a framewise divergence large without changing the decoded words. Examine decoded-prefix stability and alignment-aware measures; do not declare a universal Jensen-Shannon threshold.

High blank probability or low entropy is not a correctness certificate. Evaluate non-blank tokens, rare names, numbers, silence and code-switch boundaries separately.

Changing `B fifteen` to `B15` is formatting, not new acoustic evidence. Preserve the literal transcript and put optional formatting into a separately attributed Bolio/LibreOffice proposal.

## 6. Streaming state contract before adaptive exits

Weight sharing across depth must not be confused with recurrence across audio time. A causal attention/convolution design may require a distinct cache/history for each logical depth even when those passes reuse parameters.

If a chunk exits at depth two and the next needs depth six, higher-depth historical state may be missing. Reusing a stale or shallower cache can change recognition silently. One-frame-shifted posterior feedback alone does not prove causal attention or bounded lookahead.

Compare and document these candidate policies before any adaptive-depth promotion:

- Maintain all depth states: measure whether the upkeep cancels the advertised compute savings.
- Replay a bounded retained acoustic window when escalating: include replay latency and peak state in the budget.
- Use a state-consistent fixed-depth streaming path with separately bounded refinement: preserve source offsets and explicit correction events.

None is a selected architecture. An unsupported transition must fail clearly rather than substitute a different state's cache.

Required invariants:

- Fixed documented lookahead, retained-audio window, cache ownership and memory limits.
- Explicit session reset, cancellation and deterministic replay for a declared depth schedule.
- Stable audio offsets and native scripts across partial and committed events.
- No silent rewriting of a committed transcript; use the existing versioned correction history.
- A p95 compute deadline and maximum depth. Budget exhaustion can return uncertainty or wait for more audio; it does not force a commit.

Proposed diagnostic fields, not an automatic transcript-schema change:

```yaml
logical_depth: pending
executed_block_applications: pending
source_audio_range: pending
lookahead_ms: pending
state_policy_revision: pending
depth_stability: pending
calibrated_error_estimate: pending
compute_exit_reason: pending
transcript_commit_reason: pending
precision_map_revision: pending
```

## 7. Chronological experiment cards

All cards are unrun. Evaluation/profiling budgets start only after their prerequisites exist. Training and dataset acquisition need separate explicit budgets; no downloads, jobs or teacher pipelines are authorized here.

### ASR-REC-01: fixed shared-depth baseline

- Prerequisite: Zero's owned preprocessing, a working small CTC checkpoint, unseen-speaker/audio evaluation and a reproducible floating-point runtime.
- Hypothesis: partial depth sharing lowers unique weight storage at an acceptable held-out recognition cost.
- Controls: A has 12 unique blocks; B has two shared blocks repeated six times; C has two unique input blocks, two shared blocks repeated four times, then two unique output blocks. Each evaluates 12 blocks at the same width. A parameter-matched shallow model is an additional control, not a substitute for the matched-depth comparison.
- Hold fixed: data, feature geometry, vocabulary, supported languages, decoding, training examples/steps and recorded optimizer settings. Report training-time differences rather than hiding them.
- Start with a small width and only a few cycles. The illustrative 12-block comparison is not a commitment to a model tier or production depth.
- Budget: one declared device, 30-minute profiling/evaluation session after training; separate training budget required.
- Metrics: WER/CER per supported language, names/numbers, unique/serialized parameters, optimizer/activation memory, actual block work, cold/warm latency, p95 and exported weight duplication.
- Stop: unstable training, unacceptable recognition degradation or a runtime export that copies shared weights across every unrolled pass.

### ASR-REC-02: useful intermediate recognition

- Prerequisite: a reproducible fixed shared-depth result.
- Hypothesis: one shared CTC head with supervised exits provides useful intermediate predictions.
- Changes: supervision checkpoints first; loop embeddings, FiLM-style conditioning, posterior feedback and tiny per-pass residuals are separate subsequent ablations.
- Metrics: errors and calibration at each trained exit, non-monotonic refinement, additional-depth benefits/harms and head-computation overhead.
- Budget: 30-minute evaluation per variant after separately budgeted training.
- Stop: an intermediate prediction is only fluent or stable, not supported by verified audio targets.

### ASR-STATE-01: bounded chunk transition

- Prerequisite: an explicitly causal/bounded-context model and a selected candidate state policy for testing.
- Hypothesis: a fixed depth schedule can change between chunks without stale state or unbounded replay.
- Slice: declared session duration with two-to-six and six-to-two depth transitions, silence, reset, cancellation, code switching, numbers and interrupted words where supported.
- Controls: whole-session replay of the same chunk/depth schedule, identical lookahead and source precision. Compare fixed-depth runs separately.
- Budget: one 30-minute state/profiling run; no adaptive policy yet.
- Metrics: outputs/timestamps, correction provenance, memory plateau, replay cost and p95 transition latency.
- Stop: stale state, unexplained output changes, missing source history or unbounded retention.

### ASR-EXIT-01: calibrated marginal-benefit stopping

- Prerequisite: useful intermediate outputs and a passing bounded-state experiment.
- Hypothesis: a simple calibrated stopping rule reduces average work without exceeding predeclared recognition/false-commit tolerances.
- Begin with dev-set analysis of entropy, non-blank margins, aligned hypothesis change and temporal stability. The label is whether more permitted depth helps/hurts against verified targets; it is not agreement with the deepest output alone.
- A compute controller initially returns `continue_depth`, `stop_depth`, or `wait_for_audio`. Transcript commitment remains a separate policy using acoustic evidence, temporal context and calibrated risk.
- Budget: 30-minute held-out evaluation; a learned typed decision head needs a separate training card after rules have a baseline.
- Metrics: average/p95 depth and latency, replay/controller overhead, false exits, false commits, partial churn, calibration, names/numbers and selective error under abstention.
- Stop: fewer average loops hides tail-latency spikes, altered lookahead, dropped words or confident shared mistakes.

### ASR-PREC-01: precision across recurrent states

- Prerequisite: understood floating-point recurrence, runtime profiling and ASR-MEM-01's ordinary INT8 controls.
- Hypothesis: quantizing one selected shared projection lowers measured memory at acceptable error across every allowed exit.
- Order: INT8, selected INT4, recovery QAT, and only later 2-bit/binary/variable-rank representations. Keep frontend/head precision unchanged initially; sensitivity determines later protection.
- Calibrate using train/dev states from all deployed depths and transition types. Re-evaluate confidence separately for each precision/depth configuration.
- Budget: 30-minute evaluation per variant; QAT and custom packed kernels require explicit additional budgets.
- Metrics: actual operator precision, packed/resident/temporary bytes, recurrent-error amplification, WER/CER, stability, false commits, calibration and latency.
- Stop: precision harms critical slices, expands to an unbudgeted full-precision copy, or silently changes supported exits.

## 8. Indic evaluation and conditional specialization

Use distinct Hindi, English and Hinglish slices when supported, with unseen speakers, native-script targets, code-switch boundaries, proper names, numbers, spelling alternatives, accents, spontaneous speech and laptop-microphone noise. Unsupported languages are not counted as successes.

Keep raw recognition metrics separate from normalized display metrics. Multi-reference evaluation can acknowledge legitimate alternatives without forgiving wrong names or amounts. Declare exactly which normalization maps are used.

Only after the core controls pass, test a language/script auxiliary head or a small conditional adapter. Routing errors can be especially damaging at code switches; do not assume one language label per utterance.

Local document vocabulary may provide bounded bias among acoustically plausible alternatives. It cannot manufacture a word because the current Writer/Calc document expects it. Preserve candidate scores, context source and the original transcript.

The decision-kernel direction is compatible with this plan, but the first controller is a measured rule, not a parliament of generative agents. Repeated shared-model predictions are correlated features, not independent votes.

## 9. Device and release gate

The 6GB RTX 2060 is an initial small-model training/profiling target with measured shapes; it is not a promise of large-teacher distillation. CPU is a broad reach target; Metal/MLX, CUDA and WebGPU are separate backend experiments, not automatic compatibility.

Record dataset/checkpoint/runtime hashes, CPU threads, actual Mac chip/RAM, power mode, source/export equivalence, cold start, steady/peak process memory, accelerator allocations, lookahead, state/replay policy and every chosen exit.

Do not sum overlapping unified-memory reports. CPU utilization is not a joule measurement. Parameter efficiency, compute efficiency and confidence quality are separately reported outcomes.

Research classifications: Oruk is `watch`; LARM, latent/group recursion and early exits are `prototype principles after baseline`; low-bit speech references are `controlled compression hypotheses`; external systems remain `do-not-depend`. None changes the Zero -> Tiny -> Small -> Core progression.


## 10. External reference, 2026-11-05: looped elastic depth at scale

NVIDIA Nemotron-Labs Dory 1.0 (4B, text-only, English plus code, OpenMDW-1.1, Oct 2026) is a strong open example of this plan's idea:
- **Layout:** 8 input layers, then a shared 20-layer block looped 1–4 times from one checkpoint, then 8 output layers.
- **Input reinjection:** the input is fed back in at every loop.
- **Cache:** KV is kept for the last loop only, so memory does not grow with loops.
- **Gains:** largest from 1→2 loops.

Lessons for Shruti's experiment cards:
- train with randomised loop counts so every count works;
- reinject the input each loop;
- keep streaming-cache memory independent of loop count;
- expect diminishing returns after 2 loops.

**Kill test:** at matched parameter count, 2 loops do not reach a 2×-wider non-looped model's WER.

Not a dependency and not evidence for speech. Earlier anchors: Universal Transformers (2018), Huginn (2025), Mixture-of-Recursions (2025). See `BLUEPRINT_2026_11.md` §6.
