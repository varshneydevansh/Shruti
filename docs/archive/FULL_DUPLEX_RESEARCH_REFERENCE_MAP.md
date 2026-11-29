# Full-Duplex Research Reference Map

## Boundary

These systems, papers, datasets, protocols, and benchmarks are research references. They are not Shruti/Bolio dependencies, teachers, label sources, verifiers, or product backends.

Open weights may enter an internal experiment only after license, version, provenance, model role, and deployment restrictions are recorded. Promotion depends on Shruti-owned fixtures and evaluation.

## Classification vocabulary

- `adopt now`: implement the general mechanism in Shruti/Bolio now.
- `prototype`: test an owned implementation or a license-approved internal weight experiment.
- `watch`: relevant, but premature or too expensive.
- `reject as core`: do not make it the Shruti/Bolio product foundation.

## System architecture references

| Reference | Main contribution | Decision for Shruti/Bolio |
| --- | --- | --- |
| [Continuous voice system architecture](https://openai.com/index/continuous-voice-interaction-with-gpt-live/) | Dedicated media path, stateful continuous inference, speculative/authoritative conversation views, asynchronous reasoning/tool delegation, background context compaction, transport startup work | `adopt now` as system concepts; no external service dependency |
| [Moshi](https://arxiv.org/abs/2410.00037) and [official implementation](https://github.com/kyutai-labs/moshi) | Dual-stream full-duplex speech-text model, temporal/depth transformers, Mimi streaming codec, local Rust/MLX paths | `prototype/watch`; primary native-duplex architecture reference |
| [PersonaPlex](https://research.nvidia.com/labs/adlr/personaplex/) | Moshi-based full duplex with text role and audio voice conditioning; real and synthetic conversational training | `watch`; training-data and controllability reference, not local Tiny target |
| [Synchronous LLMs](https://arxiv.org/abs/2409.15594) | Makes language modeling synchronous with real time and uses large synthetic spoken-dialogue training | `watch`; useful temporal-training hypothesis |
| [Efficient and Direct Duplex Modeling](https://arxiv.org/abs/2505.15670) | Continuous streaming user encoder, assistant codec output, channel fusion, reduced speech-pretraining burden | `prototype`; strong future Shruti Duplex Small direction |
| [DuplexMamba](https://arxiv.org/abs/2502.11123) | Streaming speech encoder and duplex decoding using state-space components | `watch`; evaluate only after dense streaming baselines |
| [Freeze-Omni](https://arxiv.org/abs/2411.00774) and [implementation](https://github.com/VITA-MLLM/Freeze-Omni) | Streaming input/output, frozen language backbone, chunk-level state prediction | `prototype` state-control ideas; reject as product dependency |
| [Mini-Omni2](https://arxiv.org/abs/2410.11190) | Limited-data multimodal alignment and command-driven interruption | `watch`; earlier reproducibility reference, not true target behavior |
| [DuplexSLA](https://arxiv.org/abs/2605.20755) | User audio, assistant audio, and structured action streams on a shared 160 ms clock | `prototype/watch`; direct relevance to future Bolio voice actions |
| [Chronological Thinking](https://arxiv.org/abs/2510.05150) | Strictly causal incremental reasoning during listening | `watch`; useful after D2 floor control works |

## Turn and floor-management references

| Reference | Main contribution | Decision |
| --- | --- | --- |
| [Voice Activity Projection](https://arxiv.org/abs/2205.09812) | Self-supervised prediction of future two-speaker voice activity | `adopt now` as an owned turn-prediction task |
| [Realtime VAP](https://arxiv.org/abs/2401.04868) | Demonstrates continuous VAP operation on CPU | `prototype` for Shruti Turn Tiny |
| [LLM-Enhanced Dialogue Management](https://arxiv.org/abs/2502.14145) | Compact semantic state model predicting turn switching, completion, and intentional interruption | `prototype` using smaller owned classifiers first |
| [SoulX-Duplug](https://arxiv.org/abs/2603.14877) | Plug-in streaming state predictor jointly using streaming ASR and semantic information | `prototype`; closest modular reference for Shruti Turn |
| [Survey: From Turn-Taking to Synchronous Dialogue](https://arxiv.org/abs/2509.14515) | Engineered versus learned synchronization taxonomy and evaluation dimensions | `adopt now` for terminology and planning |
| [Architectural hierarchy and interaction ontology survey](https://arxiv.org/abs/2606.19453) | Distinguishes where duplex decisions occur and formalizes moment-to-moment states | `adopt now` as a review checklist |

## Open-weight comparison candidates

| Candidate | What it can test | Constraint and disposition |
| --- | --- | --- |
| [Moshi](https://github.com/kyutai-labs/moshi) | Native full duplex, codec timing, interruption, quantized local runtime | Internal architecture/runtime comparison; too large for primary RTX 2060 path |
| [PersonaPlex](https://github.com/NVIDIA/personaplex) | Full-duplex role/voice conditioning and conversational dynamics | License review required; 7B-class research checkpoint |
| [MiniCPM-o](https://github.com/OpenBMB/MiniCPM-V) | Full-duplex audio/video streaming in a 9B-class omni model | Comparison only; not Shruti Tiny/Small foundation |
| [Qwen2.5-Omni](https://github.com/QwenLM/Qwen2.5-Omni) | Chunked multimodal input, streaming text/speech output, 3B/7B scale | Compare speech reasoning/streaming under license; not evidence of Indic duplex quality |
| [GLM-4-Voice](https://github.com/zai-org/GLM-4-Voice) | Low-rate speech tokenizer and streaming speech decoder | Codec/synthesis research reference; Chinese/English bias |
| [Step-Audio](https://github.com/stepfun-ai/Step-Audio) | Speech understanding, generation, and spoken conversation evaluation | Benchmark/reference; language and license review required |
| [Freeze-Omni](https://github.com/VITA-MLLM/Freeze-Omni) | Modular streaming and chunk-level state control | Reference/control only |

General omni models do not replace Shruti's dedicated streaming acoustic evidence, timestamps, partial/committed states, or uncertainty contract.

## Benchmark and dataset references

| Reference | Coverage | Shruti use |
| --- | --- | --- |
| [Full-Duplex-Bench](https://github.com/DanielLin94144/Full-Duplex-Bench) | Pause handling, backchannels, turn-taking, interruption, overlap, dynamic realtime evaluation, and tool use under disfluency | Reimplement compatible Shruti fixtures and metrics; do not make external judge output authoritative |
| [HumDial full-duplex study](https://arxiv.org/abs/2604.21406) and [challenge resources](https://github.com/ASLP-lab/Hum-Dial) | Dual-channel interruption, rejection, overlap, third-party speech, and English/Chinese data | Research/evaluation reference; verify dataset terms before any use |
| [M3-DuplexBench](https://arxiv.org/abs/2607.29125) | Multi-turn, multilingual, multidomain evaluation in English/Japanese | Evidence that behavior must be evaluated per language; adapt concepts for Indic fixtures |
| [DuplexSLA-Bench](https://github.com/hyzhang24/DuplexSLA) | Pause, interruption, backchannel, and in-conversation actions | Reference for Bolio/Kriti action timing evaluation |
| [VoiceBench](https://github.com/MatthewCYM/VoiceBench) | Spoken instruction following, reasoning, safety, and assistant response quality | Secondary content-quality scorecard, not duplex timing proof |

Public benchmarks do not establish Hindi-English or Indic full-duplex readiness. Shruti must own consented fixtures for code-switching, regional accents, interruption, hesitation, echo, and speech directed at others.

## Audio and transport references

| Reference | Contribution | Decision |
| --- | --- | --- |
| [WebRTC Audio Processing Module](https://webrtc.googlesource.com/src/+/7c793a7dbe548735fe9e1d107e00d17937202f47/modules/audio_processing/g3doc/audio_processing_module.md) | Echo cancellation, noise suppression, and automatic gain control required for realtime communications | `adopt now` as functional requirements; implement/evaluate through the chosen owned boundary |
| [SPED IETF draft](https://datatracker.ietf.org/doc/html/draft-hancke-webrtc-sped-00) | Parallel ICE/DTLS work reducing WebRTC startup round trips | `watch`; unnecessary for same-device local mode |
| [Mimi through Moshi](https://arxiv.org/abs/2410.00037) | Low-latency streaming neural audio codec used by a native duplex model | `watch/prototype` for future native duplex; not required for D1/D2 |
| [SimulTron](https://arxiv.org/abs/2406.02133) | Causal on-device streaming speech-to-speech translation with bounded delay | `watch`; useful evidence for mobile causal streaming, not conversational duplex itself |

## Research conclusions

1. Build D1/D2 before training a native duplex model.
2. Keep the media path small, bounded, stateful, and independent from tools.
3. Treat echo cancellation as a first-class requirement.
4. Use both acoustic future-activity and transcript semantics for floor control.
5. Preserve speculative and authoritative conversation views.
6. Make synthesis interruptible and independent from recognition.
7. Use asynchronous, cancellable delegation for Kriti, aKriti, and LibreOffice.
8. Evaluate interaction timing separately from ASR accuracy and response intelligence.
9. Create owned Hindi-English and Indic duplex fixtures.
10. Promote native duplex weights only when they beat the engineered system under a declared device budget.

