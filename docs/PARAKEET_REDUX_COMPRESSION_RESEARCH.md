# Ternary ASR compression research: Parakeet Redux

Recorded: 2026-09-21. Status: research reference; no weights or runtime adopted.

Source: https://huggingface.co/moondream/parakeet-redux

## Evidence and limits

The model card describes a compressed parakeet-tdt-0.6b-v3 checkpoint with unchanged architecture and tokenizer, and ternary encoder weights (-1, 0, +1). Reported weight storage falls from 1.2 GB to 178 MB. This is not a total resident-memory measurement. The card declares CC-BY-4.0; any future weight adoption requires recording the exact revision, attribution and upstream lineage separately from Shruti's code license.

Author-reported WER percentages, not reproduced by Shruti:

| Evaluation | Original | Redux |
|---|---:|---:|
| Seven English sets, average | 6.26 | 6.55 |
| FLEURS, 25 supported languages | 11.62 | 10.56 |
| Business speech | 6.15 | 6.96 |
| Nine noise conditions | 6.72 | 9.04 |
| Eleven full TED-LIUM talks | 2.71 | 2.51 |

The 25 languages do not include Indic languages. Aggregate improvement hides individual language regressions. English deterioration is 0.29 percentage points, not 0.29 percent relative. Noise robustness is a material weakness for dictation and meeting capture.

The 113x audio/wall-clock throughput result uses eight AMD EPYC 9575F physical cores with AVX-512. The M2 MacBook Air CPU result is 38x on a 50-utterance subset. All speed results use the author's Photon runtime. They do not prove Shruti performance, streaming commit latency, phone performance, or power efficiency. Use explicit audio-seconds/wall-seconds throughput and its inverse RTF in our reports to avoid terminology ambiguity.

Long recordings are segmented using a VAD head on the encoder subsampler into segments of at most 30 seconds. The original uses a different long-audio pipeline, so the long-form comparison does not isolate weight compression. This is not proof of bounded-context streaming ASR.

The public card does not specify a reproducible forgetting-minimization and recovery-training recipe. Do not invent one or attribute our proposed experiments to the authors.

## Owned experiment: ASR-COMP-01

Prerequisite: a working Shruti checkpoint, fixed held-out data, streaming transcript contract, and declared hardware budget.

Hypothesis: reduced encoder weight traffic improves CPU throughput and footprint while preserving acceptable recognition and streaming behavior.

1. Record the baseline model, data split, frontend, decoding settings, hardware, thread count and precision.
2. Measure FP16/FP32 as supported and an INT8 variant before attempting ternary compression.
3. Implement an independent ternary training experiment. Candidate techniques include quantization-aware training with higher-precision master weights and supervised recovery using authorized transcriptions. These are hypotheses, not a recovered external recipe.
4. Keep sensitive operations at higher precision where measured error requires it; record scales, packing overhead, accumulator precision and tensors excluded from quantization.
5. Measure unpacking and memory traffic. A compact file that expands to floating-point execution is not evidence of a compact or fast runtime.
6. Implement packed CPU kernels only after profiling establishes the bottleneck. SIMD availability, thread count, caches and activation costs must be reported.
7. Independently test a small VAD head sharing early acoustic features against the existing segmentation path.

No external runtime, teacher outputs, labels or verifier enter this experiment. External weights remain subject to the existing explicit candidate gate.

## Promotion evidence

- Per-language CER/WER, Hindi-English code switching, names, numbers and terminology.
- Noise, distant microphones, silence and overlapping speech; report deletions, substitutions and insertions.
- Timestamp error, confidence calibration and false certainty.
- Partial transcript churn, first-partial latency and finalization latency.
- Package size, peak resident RAM/VRAM, startup, sustained throughput, thermal behavior and power where measurable.
- Matched ablations for weight compression, recovery training, segmentation and runtime changes.

Declare acceptable quality and latency budgets before running the experiment. Reject variants that exceed them even if average WER or clean-audio speed improves. The RTX 2060 6GB supports smaller experiments; the published 600M compression training cost is not established.

Model tier eligibility depends on measured deployment cost and quality, not parameter count alone. Zero remains the first learning milestone; compression does not replace it.
