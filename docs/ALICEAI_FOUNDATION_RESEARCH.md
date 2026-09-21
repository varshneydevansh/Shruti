# AliceAI Foundation: relevance and deployment limits

Recorded: 2026-09-21. Status: architecture reference only; no adoption.

Source: https://huggingface.co/yandex/AliceAI-Foundation-80B-A3B-Base

## What the release establishes

The official card identifies a pretrained autoregressive text model, with Russian and English language tags and Apache-2.0 metadata. It is a base checkpoint without a subsequent alignment/post-training stage, not a ready instruction-following product. The card lists:

- 80B total parameters and 3B active per token;
- 262,144-token context;
- 48 layers arranged as twelve repetitions of three KDA/MoE layers followed by one gated-attention/MoE layer;
- 512 routed experts, top-10 routing and one shared expert;
- one multi-token prediction layer;
- a 129,024-entry SentencePiece BPE vocabulary.

These are provider descriptions, not locally reproduced results. Russian/English results do not establish Indic accuracy, acoustic recognition, or visual document understanding.

## Project placement

| Project layer | Decision |
|---|---|
| Shruti acoustic encoder, ASR or TTS | No direct fit: the released model is text-only. |
| Bolio transcript summaries and commands | Possible task class for text models, but this checkpoint is too large for our local target and needs adaptation/evaluation. |
| aKriti OCR, layout and visual grounding | No direct fit: no visual input path is established by this release. |
| Kriti reasoning over structured document evidence | Relevant architecture research; not a selected base. |
| Future owned compact models | Candidate small-scale hybrid-attention, routing and speculative-decoding ablations after a baseline exists. |

## Transferable hypotheses

1. Hybrid recurrent/attention layers could reduce cache costs while retaining some exact retrieval capability. Measure cross-page evidence retrieval, copied numbers, long-distance references, cache growth and precision stability. Periodic attention still carries context-dependent cost; do not claim the entire model has constant cache.
2. Sparse routing trades active computation against stored capacity. Measure total weights, expert traffic, routing overhead and memory locality. Do not copy the published layer ratio or expert count without experiments.
3. A multi-token prediction head may support speculative decoding. Speed requires runtime support, verification by the target model, adequate acceptance rate and favorable workload; the presence of a head alone establishes no speedup.
4. Language-specific data and evaluation deserve separate measurement. Vocabulary size alone does not establish efficient Hindi tokenization or reliable transcription. Preserve a borrowed checkpoint's tokenizer initially.

## Compute boundary

For 80B parameters, idealized weight-only storage is approximately 160 GB at 16 bits or 40 GB at 4 bits, before quantization metadata, activations, recurrent states, attention caches and runtime overhead. Three billion active parameters do not reduce the stored model to 3B.

The published LoRA example targets four GPUs with 80 GB each. This is their example configuration, not a universal minimum. The full checkpoint is not a practical RTX 2060 6GB or ordinary local-client choice. Do not download it for the current milestones.

## Next experiment boundary

Keep this in the research backlog. If an owned compact baseline exposes a measured cache or decoding bottleneck, reproduce one architectural idea at a time under the same data, parameter, memory and latency budget. Never use language-model plausibility to silently rewrite acoustic transcripts or documentary source evidence.
