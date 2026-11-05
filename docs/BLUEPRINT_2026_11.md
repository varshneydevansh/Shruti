# Shruti Blueprint, November 2026

Recorded: 2026-11-05.
Status: research blueprint, planned and unrun. No model, accuracy, latency, privacy or novelty result is established here.

The full cross-project blueprint lives in the aKriti repo at `docs/akriti-vinti-shruti-blueprint-2026-11.md`. Cited evidence is local in `~/aKriti/LOCAL_DOCS/claude-finalization-2026-11-01/evidence/` (`research-shruti-validation.md`, `research-shruti-clever-engineering.md`, `redteam-2026-11-05.md`).

## 1. The shared pattern

> cheap proposer → small exact verifier → expensive computation only where it fails → every decision logged with a stated error rate.

For Shruti, that means:
- a fast streaming pass proposes;
- confidence selects the uncertain spans;
- only those spans get the long-lookahead (or more-loops) second pass.

## 2. Landscape facts that changed (verified 2026-11-05)

| Fact | Consequence |
|---|---|
| NVIDIA Nemotron-3.5-ASR-Streaming 0.6B (June 2026, cache-aware FastConformer-RNNT, **OpenMDW-1.1** weights). FLEURS-hi WER is **6.8 at 1.12 s chunks with the language given, 8–11 at dictation latency**; Vaani 20.2. ONNX and Core ML ports exist. | A good open streaming Hindi model exists. Hinglish quality is **unmeasured**. A community Hinglish fine-tune exists. |
| Nemotron-3.5-Transcribe 30B-A4B (Oct 2026, OpenMDW): 19.28 WER on MUCS Hindi-English | Best open Hinglish teacher found (offline). |
| udgamlabs/shruti is now a family of ~30 MB streaming models in 6 languages with keyword biasing, releasing almost weekly | **Public name must change.** Speed matters. |
| HF Open ASR Leaderboard added Hindi (Aug 2026; Monsoon test set, OIWER via `voi_oiwer`) | Use it as a public evaluation anchor. |
| Kokoro and Piper are the only on-device Hindi TTS; neither handles Hinglish. Maya 2 (Apache, 2.5B), Indic Parler, IndicF5 and Veena are permissive teachers. | A small distilled Hindi/Hinglish TTS is unoccupied. |
| No open Indic full-duplex model | Speech-to-speech = cascade (STT → small LLM → TTS), evaluated on IndicFDB. |
| ONNX Runtime via sherpa-onnx reaches Mac, Windows, Linux, Android, iOS and browser for STT and TTS, with streaming and hotwords | One shipping engine. The owned logic goes in a Rust core (`lipi-core`, shared with aKriti). |

## 3. Thesis items: verdicts

| Item | Verdict |
|---|---|
| Phonetic/akshara-first | Prior art exists. Keep as a **hypothesis** that must beat grapheme ASR + per-word IndicXlit. |
| Per-word script renderer | **Core contribution.** Re-rendering after decoding, per-user Roman profiles and per-word overrides were not found elsewhere. |
| Schwa recovery | Unstudied in ASR. **Required by the renderer** (Devanagari→Roman needs schwa deletion) and reusable as the TTS front end. |
| Lattice instead of audio | Open as a retention policy. Privacy unproven until a speaker-ID attack is measured. |
| Matryoshka / nested tiers | Open but expensive; last. Looped depth is an alternative (§6). |
| Decoder vocabulary biasing | Solved (NeMo GPU-PB/TurboBias, sherpa-onnx hotwords). Adopt it. |
| Self-supervised pretraining | Needs rented GPUs; a learning exercise on the Mac. |

## 4. Engine (top 5, planned)

1. **Renderer as a weighted transducer with a per-user profile.**
   - Spelling rules are weighted and learned from the user's corrections, smoothed toward global defaults. One fix ("kamala"→"kamal") generalises to every similar word.
   - A two-state Viterbi pass with a switching penalty chooses Devanagari or Roman per word and suppresses flicker.
   - Kill: simulated-user tests on Dakshina show no gain over IndicXlit per-word.
2. **One vocabulary entry for both scripts.** Run the renderer in reverse to expand an entity into all script/spelling variants under one ID, then feed them to the adopted trie biasing.
3. **Free second pass.**
   - The same Nemotron weights decode at 80 ms (WER ~8.1) or 1.12 s lookahead (~6.8).
   - Stream short, then re-decode low-confidence spans long, from a saved encoder state (~6 MB).
   - Unverified: whether lookahead can switch mid-stream while reusing the cache. Test first.
4. **Lattice instead of audio.**
   - Size: ~2 KB/min pruned, vs ~120 KB/min for compressed audio.
   - Privacy test: a speaker-ID attacker trained on transcript vs lattice vs posteriors. The lattice passes only if it leaks ≤ 5 points more than transcript-only.
   - Reused for corrections, n-best input to the speech-to-speech LLM, and RL data.
5. **Shruti Tiny trained by GRPO**, with teacher transcripts as reward references, not targets.
   - The reward is computed after rendering with a script-agnostic metric (OIWER/SN-WER).
   - arXiv 2610.32572 reports fine-tuning copies nearly all teacher errors while GRPO passes on about 27%.

**Killed by arithmetic:**
- MLA-style streaming-cache compression: the cache is ~1% of int4 weights.
- A hashed personal memory in place of a trie: Aho–Corasick is already constant time per step.

## 5. Build order

1. Evaluation harness: Hindi Open ASR Leaderboard set, MUCS, Vaani, IndicVoices; OIWER + SN-WER (see `EVALUATION.md` §15).
2. **2-week demo:** Nemotron baseline + renderer + schwa module, on the Mac.
3. Renderer profile learning and dual-script biasing.
4. Lattice store + leakage study.
5. Shruti Tiny (phonetic + grapheme heads; GRPO). The looped-encoder variant is a candidate (§6).
6. Small distilled Hindi/Hinglish TTS → cascade speech-to-speech.
7. Native full duplex: not planned.

**Ownership note.** Building on Nemotron (or distilling from it) beyond *evaluation* requires the **pending ownership amendment**: permissive open weights (Apache-2.0, MIT, BSD, OpenMDW-1.1) as bases or teachers, with a per-artifact licence check. Until it is accepted, `OWNERSHIP_AND_LICENSING.md` governs, and Nemotron is an evaluation baseline only.

## 6. Looped depth (external reference, 2026-11)

NVIDIA Nemotron-Labs Dory 1.0 (4B, text-only, English, OpenMDW) is a strong open example of a looped/elastic-depth model:
- a shared block runs 1–4 times from one checkpoint;
- only the last loop's KV cache is kept;
- most of the gain comes from 1→2 loops.

It is not usable directly here. It supports the hypothesis in `RECURSIVE_AND_LOW_BIT_ASR_RESEARCH_PLAN.md`: the phone runs fewer loops and the laptop more; uncertain spans get more loops as the second pass.

Kill test: at matched parameters, 2 loops do not reach a 2×-wider non-looped model's WER.
