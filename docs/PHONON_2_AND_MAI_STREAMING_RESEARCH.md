# Phonon-2 and MAI Streaming Research

Recorded: 2026-10-01.

Status: public research reference. No external weights, inference package, hosted service, training recipe, or teacher outputs have been adopted. Published results below are external evidence, not measured Shruti performance.

## 1. Sources and evidence boundaries

| Source | Purpose |
|---|---|
| [Phonon-2 model card](https://huggingface.co/FermionResearch/Phonon-2) | Model lineage, English coverage, licensing metadata, benchmark table |
| [Phonon-2 release](https://www.fermionresearch.com/research/phonon-2/) | Packed format, execution precision, hardware and speed methodology |
| [Speech documentation](https://www.fermionresearch.com/docs/speech/) | Startup, chunking, live hypotheses and finalization behavior |
| [Phonon repository](https://github.com/fermionresearch/phonon) | Public engineering reference; no code copied |
| [One-eighth-the-bits research](https://www.fermionresearch.com/research/one-eighth-the-bits/) | Related LLM quantization-aware training concepts; not the complete Phonon-2 ASR recipe |
| [Microsoft model overview](https://microsoft.ai/models/mai-transcribe-2/) | Non-streaming model's capabilities; not evidence for streaming ranking |
| [Streaming API listing](https://vercel.com/ai-gateway/models/mai-transcribe-2-streaming) | Streaming API availability and listed pricing |
| [AA streaming leaderboard](https://artificialanalysis.ai/speech-to-text/streaming) | Benchmark context; dynamic numeric ranking was not independently extracted |
| [AA methodology](https://artificialanalysis.ai/methodology/speech-to-text) | Partial/final timing, endpointing, normalization, dataset weighting |

Releases and documentation can change. Recheck exact versions before an executable comparison. No external runtime is required for the owned experiment.

## 2. Phonon-2 findings

The model card identifies an English quantized derivative of NVIDIA Parakeet TDT 0.6B v3, with CC-BY-4.0 weight metadata. The release describes five learned encoder levels at about 2.1 stored bits per weight. Its 164 MB download is not a resident-memory measurement.

The published runtime expands the encoder to INT8 on CPU and a dense 16-bit representation on Apple/NVIDIA GPUs. Reported speed excludes loading: 174x real time on M5 MacBook Air GPU, 40x on its CPU, and 142.8x on eight Zen 5 cores. The H100's 6,680x figure uses batch 128.

The seven-English-set average WER is 5.21%, versus 4.96% for its teacher and 5.69% for Parakeet Redux. Phonon-2 beats its teacher on some slices, not the aggregate. This comparison establishes no Hindi or Hinglish performance. Results and hardware speeds are author-reported; we have not reproduced them.

The relative WER increase over the teacher is approximately `(5.21 - 4.96) / 4.96 = 5.0%`. The absolute difference is 0.25 percentage points. A word-accuracy retention ratio can hide this difference, so Shruti reports both absolute and relative error changes.

Licensing metadata is a candidate-screening input. Any adopted weights would require an exact revision, upstream lineage, license/notice record, supported language list, and explicit disclosure in the model manifest.

## 3. Throughput and live dictation

Phonon's documentation describes roughly 10-40 seconds to load an engine, a first live hypothesis after about 0.35 seconds of speech, updates about twice per second, and finalization after about 0.7 seconds of silence or a 30-second cap. Long files use pause-based windows. These are documented behavior claims, not measurements on our hardware.

Batch speed cannot establish a causal encoder, bounded streaming state, or low dictation finalization latency. Evaluate these independently.

## 4. MAI streaming findings

The supplied announcement reports 2.5% final/partial WER, 0.13-second final latency, and a first-place ranking. The accessible leaderboard text did not expose these exact current values, so retain them as supplied announcement claims rather than independently confirmed results. The API listing confirms a hosted streaming offering and lists $0.54 per audio hour; no downloadable weights were established from the inspected sources.

AA's first-partial metric selects a partial after detected speech end. It does not mean the first text after speech begins. Its final timing commonly starts when a VAD endpoint signal is sent; network delay is included. Its benchmark weights AA-AgentTalk at 50%, VoxPopuli at 25%, and Earnings22 at 25%.

Use this as a product benchmark for timing definitions and responsiveness. Its aggregate WER is not directly comparable to Phonon-2's seven-set mean or to Shruti's Hindi/English fixtures.

## 5. Owned research hypotheses

| Hypothesis | Concept to learn | Measurement that could reject it |
|---|---|---|
| INT8 weights reduce actual resident memory | Quantization scales, integer accumulation, runtime dispatch | Full expansion or runtime overhead cancels the saving |
| Reused buffers reduce activation peaks | Tensor lifetimes, allocator reuse, contiguous layout | Lower allocation counts without lower peak memory |
| Tile-local unpacking preserves a compact encoder | SIMD, cache locality, packed codes, memory bandwidth | Unpacking costs exceed saved traffic or temporary storage |
| QAT recovers low-bit accuracy | Quantized forward pass, gradient approximation, master weights | Accuracy/noise regressions survive recovery training |
| Bounded causal state controls session memory | Chunked attention/recurrent state, eviction, timestamps | Memory growth, dropped context, or increased partial churn |
| Extra decoding only on uncertain spans improves the tradeoff | Calibration, search budgets, acoustic evidence | More latency or false corrections without an accuracy gain |

Each is a hypothesis, not a novel technique or guaranteed improvement. Prioritize whichever cost dominates the measured baseline. ASR encoders may be compute-bound or activation-bound; do not assume weight bandwidth is always the limiting factor.

## 6. Development order

1. Complete Zero's owned recognizer and unseen-audio accuracy report.
2. Freeze checkpoint, preprocessing, decoder, normalization, and evaluation fixtures.
3. Run the [ASR-MEM-01](ASR_MEMORY_EXPERIMENT_PLAN.md) baseline profile.
4. Compare INT8 using a matched runtime and one fixed device.
5. Separately test buffer reuse if activation/allocation costs dominate.
6. Establish Tiny's causal streaming and sustained-session gates.
7. Consider INT4, QAT, tile unpacking, or selective decoding as individually budgeted ablations.

CPU, RTX 2060, and Mac runs have separate baselines. Native CPU inference is the first broad-device target; WebGPU is a GPU browser API, while WASM CPU inference is a separate backend requiring its own measurements.

## 7. Bolio and aKriti connection

Bolio presents provisional text and inserts committed text through the existing transcript contract. Preserve recognized speech separately from optional polished prose. Acoustic evidence and correction history remain available.

An eventual aKriti adapter may offer document vocabulary for contextual biasing. Evaluate false insertions and names/numbers, especially when suggested vocabulary resembles the audio but was not spoken. An aKriti text verifier cannot resolve acoustic ambiguity without access to suitable speech evidence.

These findings add no TTS or duplex prerequisite to the first Shruti recognizer. The model/runtime, application, and document integration remain separate project responsibilities.
