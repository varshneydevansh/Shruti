# Memory Lifetime, Packed Execution and Bounded Repair Research

**Recorded:** 2026-10-23  
**Status:** Experimental design only. All cards below are planned and unrun.  
**Priority:** ASR first; no model, backend, kernel, training run or deployment capability is selected.

## 1. Why study an archive extractor?

Hatchzip's documented mechanism processes independently decodable units in reverse order, makes output durable, journals progress, then reclaims consumed archive space. The largest indivisible unit limits the opportunity. This is an execution-order and resource-lifetime idea, not evidence of a new speech compression method.

The useful question for Shruti is: which representations must coexist, which are being reconstructed unnecessarily, and what must remain available for correction?

Do not transfer the destructive archive behavior. Weights are reused throughout inference. Original audio may still support later words, user review or a requested recording. Neither becomes disposable merely because one forward pass or transcript commit has completed.

This plan extends the existing five lanes: compact execution, precision-aware training, bounded state, selective compute and Indic fidelity. It adds no sixth architecture lane. Precision-aware training, TTS, diarization, full duplex and general question models stay separate later experiments.

## 2. Reference map and evidence level

The project page and mechanism document were read in the preceding assessment. The papers below were checked at abstract level; detailed algorithm and hardware review remains a prerequisite for implementation. Published results are not Shruti measurements.

| Reference | Transferable question | Boundary |
|---|---|---|
| [Hatchzip mechanism](https://github.com/xevrion/hatchzip/blob/main/docs/how-it-works.md), [project page](https://xevrion.github.io/hatchzip/) | Can dependency-aware ordering reduce simultaneous live representations? | Do not copy destructive reclamation or claim its disk results as inference results |
| [FlashAttention, 2205.14135](https://arxiv.org/abs/2205.14135) | Can tiling reduce memory transfers without changing the intended operation? | GPU attention prior art, not automatic CPU/short-chunk ASR applicability or bitwise parity |
| [Emformer, 2010.10759](https://arxiv.org/abs/2010.10759) | Which history can be cached rather than recomputed? | Existing streaming-ASR prior art; memory summaries need architecture-specific context rules |
| [T-MAC, 2407.00088](https://arxiv.org/abs/2407.00088) | Can low-bit arithmetic avoid complete floating-point weight expansion? | CPU LLM lookup-table results; ASR shapes, table overhead and quality require new measurements |
| [Folding Attention, 2309.07988](https://arxiv.org/abs/2309.07988) | Are projections/feed-forward layers more important than attention scores in our short-chunk workload? | A measured ASR setting, not a universal bottleneck or approval to change model capacity |

Study concepts and implement owned components. No external engine, processor, generated labels, teacher outputs, verifier or kernel implementation is adopted. Only separately approved compatible open weights may enter a recorded lineage. Ordinary tensor/audio primitives remain plumbing under the existing boundary.

## 3. Establish a resource-lifetime ledger

~~~text
capture/resampling state
    -> PCM ring and frontend overlap
    -> spectral/log-Mel features
    -> encoder inputs, activations and history
    -> decoder candidates and provisional text
    -> policy-controlled transcript commit
             |
             +-> bounded, permissioned repair evidence
             +-> separately requested recording/history storage
~~~

This is a proposed ownership diagram, not an implemented memory manager. Transcript commitment is not acoustic truth, a durable capture checkpoint, or permission to evict all supporting evidence.

For every allocation record owner, byte size, aliasing, producer, last consumer, asynchronous completion dependency, reuse point, reconstruction cost, source interval and cancellation scope. Reuse is safe only after every consumer has finished, including pending accelerator work. A view and its backing storage are not two independent allocations.

Account for peak simultaneous usage rather than adding unrelated stage peaks:

~~~text
M_peak = max over time of:
    resident weights + live activations + retained state
    + queues/source buffers + scratch + runtime overhead
~~~

Use disjoint allocation categories where possible. Process RSS and accelerator counters are separate observed scopes; unified-memory reports may overlap. Include initialization and full-weight expansion, not only the warm inner loop. Releasing a tensor reference need not immediately reduce RSS because an allocator may retain storage.

Declare the largest indivisible working unit for the selected implementation. A kernel or normalization/context rule may require more data than an arbitrary tile. Smaller buffers do not justify changing causal context or silently clipping phonemes.

## 4. ASR-MEM-02: allocation lifetime and reuse

This formalizes the buffer-reuse follow-up already proposed by [ASR-MEM-01](ASR_MEMORY_EXPERIMENT_PLAN.md). It does not change ASR-MEM-01's isolated floating-point/INT8 comparison.

**Hypothesis:** Eliminating overlapping temporary allocations lowers actual peak memory at unchanged model precision and useful recognition latency.

Prerequisites: an owned unseen-audio control, an attributable memory/time profile and declared numerical tolerances. Live dictation claims additionally require SHR-STREAM-BASE-01's fixed bounded streaming and transcript-state control.

1. Freeze checkpoint, frontend, chunk/context policy, vocabulary, decoding, precision, endpoints, device and audio order.
2. Record a memory/time ledger and identify one unnecessary copy or overlapping temporary lifetime.
3. Change only that allocation/reuse policy. Preserve source buffers and all algorithmic history requirements.
4. Compare frame values, emissions, transcript/revision behavior, startup/steady peaks and p95 latency within declared tolerances.
5. In a separate subtrial, investigate incremental feature/history caching only if redundant computation is measured. Preserve STFT overlap, resampler/filter state, padding, offsets and causal normalization; do not combine this with the initial allocation change.

Match the reference's causal/chunk-context policy, not an unrestricted offline model. A numerical mismatch is a reported outcome, not permission to silently change the reference.

## 5. SHR-LIFE-PACK-01: tile-local packed execution

**Hypothesis:** A fixed quantized operator can reduce peak resident expansion by decoding only bounded weight tiles, or by using compatible integer/lookup arithmetic.

Start only when profiling shows weight expansion or traffic is material and the required operator is available in owned code. Freeze quantized weights, scales, precision, matrix shapes, inputs and decoder policy. Compare the same quantized representation with its expanded reference before comparing different bit widths. INT8, INT4, QAT and capacity changes are not one treatment.

Record packed bytes, metadata, expanded copies, tile scratch, activation/table storage, packing/lookup construction time, cache behavior where measurable and cold/warm operator plus end-to-end time. Numerical and recognition tolerances must be declared before execution.

Tiling can be slower; lookup tables can occupy substantial cache; more input frames can change arithmetic intensity. CPU ASR is not universally bandwidth-bound. Reject a smaller file or scratch buffer as a win if another resident allocation or p95 latency removes the benefit. A lookup-based and a tile-unpack kernel are separate conditions.

Do not write custom kernels merely because a low-bit paper is interesting. Study a toy matrix operator for learning if separately authorized; promotion requires the actual acoustic workload. Keep this lane optional after profiling/INT8, not a prerequisite for first usable dictation.

## 6. SHR-LIFE-REPAIR-01: bounded evidence lifetime

This extends SHR-REPAIR-01, not a new recognition or commitment architecture.

**Hypothesis:** Explicit evidence dependencies allow a bounded repair horizon with a useful recognition/memory/latency trade-off.

A proposed repair record binds the audio interval, original sample offsets, frontend/model/context versions, candidate/revision identity, required neighboring context, evidence availability, remaining work and deadline. These are design requirements to map onto reviewed schemas, not fields declared implemented by this Markdown.

- Freeze reader, gate and repair algorithm; vary one retention policy against a fixed-horizon control. A later selector change is a separate experiment.
- Retain the evidence required by pending work and the declared correction window. Cached summaries are not automatically sufficient to rerun an arbitrary earlier span.
- Distinguish live partials, stable display, product commit, later corrections and source eviction. A compute exit must not force a commit.
- Bound raw/feature/state caches, queues, lookahead, retries and additional model residency. Include retained alternatives and replay/rebuild work in the cost.
- On expired evidence, absent permission, cancellation or deadline exhaustion, return an explicit unavailable/uncertain outcome. Do not extend recording, invent a repair or use cloud fallback silently.
- Handle overload through declared backpressure/stop/gap behavior. Never hide lost capture samples or crop away phonemes to satisfy a memory cap.
- User-requested recording has a separate permission, storage and deletion policy. Bounded inference RAM does not imply constant disk storage or permission to delete a meeting recording.

Evaluation must include confidently wrong non-escalated words and criticality/gate misses. Test names, numbers, Hindi/English/Hinglish switches, later disambiguation, chunk boundaries, silence and noise using independently labelled eligible speech.

## 7. Checkpoints are not all the same

Keep three notions separate:

| Event | Meaning |
|---|---|
| Inference buffer reusable | Its last consumer has completed under the execution dependency graph |
| Session recovery point | Permitted source/session state has been durably recorded under a defined recovery protocol |
| Training checkpoint | Complete model/optimizer/data/RNG state published under the resumable workflow |

None implies that a spoken word is correct or that Bolio/LibreOffice may apply an edit. In-memory buffer reuse needs no per-frame disk journal. Durable session recovery is optional product work with its own privacy, I/O and failure semantics; do not fsync every audio frame by analogy with an archive extractor.

Keep original sources and approved model artifacts immutable. Reclaim scratch or redundant derived data only after dependencies permit it; never truncate the only copy of source audio or weights.

## 8. Measurements, budget and promotion

Compare one declared device/runtime/precision at a time. Record CPU threads/power mode, actual Mac hardware, process-tree scope and memory sampling limits. RTX 2060 and Colab results are separate rows, not substitutes for CPU/device proof.

Proposed first mechanics pilot: at most five minutes of eligible audio, 30 minutes wall time per condition, three warm repetitions where the cap permits, no training or model download. This is not execution approval. Declare an actual device-specific memory ceiling first, count initialization and stop with a partial report at the first limit. Paced sustained streaming needs its own longer approved budget.

Required report: supported-language CER/WER and critical-token errors; silence insertions; emission differences; onset-to-partial, commit/endpoint delay, partial churn and insertion timing; p50/p95 chunk cost and cumulative lag; peak/steady memory and state growth; repair success, lost opportunities, false corrections, coverage, unavailable outcomes and cancellation.

Use speaker/session-grouped development, calibration and sealed evaluation. Freeze acceptable accuracy, critical-error and latency margins before the run; an interval containing zero is not equivalence. Small pilots establish mechanics, not universal accuracy, a moat or release readiness. Require a second independent acoustic slice before promotion.

## 9. Chronological learning and build sequence

1. Zero: finish PCM/FFT/STFT/log-Mel, tensor/autograd, owned CTC and unseen-audio evaluation. A memorized clip is not the baseline.
2. Tiny: establish fixed bounded causal streaming, offsets, reset, partials and commit behavior. TTS/general decision models must not delay ASR.
3. Profile the fixed floating-point control and complete ASR-MEM-01's isolated supported INT8 comparison. Use the measured bottleneck, not model-file size, to select the next product experiment.
4. ASR-MEM-02: learn allocation aliasing, last-consumer liveness, ring buffers and asynchronous completion; deliver a memory timeline and one reuse comparison.
5. SHR-LIFE-PACK-01 only if justified: learn arithmetic intensity, cache tiling, SIMD, packing/scales and accumulation; compare a fixed representation before lower-bit training.
6. SHR-LIFE-REPAIR-01 only after fixed repair controls exist: learn dependency tracking, source offsets, finite queues and risk/coverage; measure the price of earlier evidence expiry.
7. Integrate only promoted behavior into Bolio and LibreOffice with preview/cancellation/permission/undo checks on the actual device. They are consuming products, not an acoustic correctness oracle.

Learning-only exercises may be smaller and earlier, but cannot establish product performance. Optional authorized training uses [complete-state resumable Colab](COLAB_RESUMABLE_EXPERIMENT_WORKFLOW.md), actual assigned hardware, eligible data and cumulative budgets; it proves neither local memory behavior nor session-capture recovery.

## 10. Decision record

For each card record status, source/code/model/configuration hashes, allocation policy, causal context, representation/operator precision, data split, device, budgets, parity tolerances, memory/time trace, recognition failures and keep/park/reject decision. Leave results absent until measured.

The possible contribution is a demonstrated evidence-preserving quality/resource frontier for local Indic ASR, not discovery of caching, tiling, quantization or journaling themselves. A novelty claim needs a separate prior-art review. This document implements none of the proposed mechanisms.
