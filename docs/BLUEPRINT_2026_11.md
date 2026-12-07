# Shruti Blueprint, November 2026

Recorded: 2026-11-05.
Status: research blueprint, planned and unrun. No model, accuracy, latency, privacy or novelty result is established here.

> **2026-11-10:** §7 corrects several claims below. Where they differ, §7 and the master spec (aKriti repo, `docs/master-spec-2026-11.md` §3) win.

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

## 7. Corrections and additions, 2026-11-10

From `sweep-shruti-references.md`, `research-shruti-tts-s2s.md` and `research-compute-efficiency.md` in the aKriti evidence folder. Planned and unrun.

### 7.1 Claims above that are now wrong or weaker

| Claim | Correction |
|---|---|
| §2: Kokoro and Piper are the only on-device Hindi TTS | Open Hindi models of about 22M and 100–110M exist (for example `saryps-labs/pocket-tts-hindi`). Open ground: Roman and mixed-script input, numbers, legal text, sizes under about 30M. |
| §2: no open Indic full-duplex model | A Hindi Moshi-based model has open weights (unverified). The cascade stays, because its text middle can be audited. |
| §2: udgamlabs/shruti is 6 languages | Now 22, with sherpa-onnx builds. |
| §2: the Hinglish teacher is 30B | It is 34B and needs data-centre hardware. Not usable on a Mac or Colab. |
| §4 item 4: the lattice feeds RL data | Without audio it cannot train the acoustic model. The "2 KB vs 120 KB" comparison was too kind to the lattice. |
| §4 item 5: GRPO passes on fewer teacher errors | Shown only for Whisper-type students. No streaming-transducer result. |
| §4 item 1: vocabulary biasing is simply adopted | In sherpa-onnx it needs beam search, which revises text already shown. |
| IndicFDB as the speech-to-speech benchmark | Not usable yet: the public repo lacks the full data and a licence. |
| Indic-Speak as a teacher | Its licence is share-alike for distilled derivatives. |

The ChatGPT deep-research reports assume the older from-scratch plan and mostly lack resolvable links. They are background, not evidence.

### 7.2 Week-one measurements (they decide the base model)

1. Nemotron streaming on Hinglish: error rate, and which script it writes English words in.
2. The same on 30 minutes of Devansh's own dictation.
3. Hindi error at dictation latency.
4. Hindi versus English loss at 4-bit.

Kill rule: if Hinglish error on MUCS is above 30% and the community Hinglish fine-tune is no better, the base changes before renderer work.

### 7.3 Engine additions

- **Three text states:** tentative, settling, committed. Committed text is never revised.
- **Decoy tests** for the vocabulary: adding "Vinti" must not damage "twenty".
- **Lattice oracle coverage** is tested before lattice privacy. Under 90% kills the lattice design.
- **Script-decision margin** is a second trigger for the second pass.
- **Typed number rendering:** lakh/crore, dates, money, sections, reversible.
- **Conformal risk control** gives accepted spans a stated error rate.

### 7.4 What no product has

Wispr Flow is the only product with a documented Hinglish mode: all-Roman, chosen by hand, one language per dictation.

1. Script chosen per word, re-renderable afterwards.
2. One vocabulary entry for both scripts.
3. Reversible lakh/crore rendering.

### 7.5 Text-to-speech and speech-to-speech

**The front end is the product.** A hobby project moved one Hindi model from 1.00 to 4.75 out of 5 on Roman input with transliteration and a timing fix alone.

Build order:
1. Speak-then-recognise harness.
2. Front end from `lipi-core`: normalisation, numbers, schwa, Roman to sounds.
3. v0 with no training: the renderer run backwards in front of an existing open Hindi voice.
4. Slot-exact read-back of numbers and dates.
5. Own model later: Kyutai's Pocket TTS recipe, about 100M then shrunk toward 18M. Needs NVIDIA; roughly $170–260 per teacher run.

Four small things not found in the search:
1. One personal transducer for spelling and pronunciation.
2. A round-trip property test of the front end.
3. An entity admission test: speak a new entry, recognise it, repair it.
4. Slot-exact verification of spoken numbers and dates.

Speech-to-speech:
- A cascade, at an estimated 0.6–0.85 s on a Mac and about 1 s on a phone.
- Court and hospital answers come from templates.
- Interpretation is consecutive, through IndicTrans2-distilled.

### 7.6 Compute

- **Mac (base M4, 24 GB):** inference, and models up to about 20M on a few hundred hours.
- **Colab:** 200 units a month, about 100–120 L4 hours.
- **Paid NVIDIA:** only the voice model from scratch.

## 8. Second round of corrections, 2026-11-11

From ten further reports; see master spec v2 (aKriti repo, `docs/master-spec-2026-11.md` §3–§4, §7.3, §12). Planned and unrun unless marked.

### 8.1 Principle

Dictation is a keyboard whose keystrokes are uncertain, like a Chinese or Japanese input method with uncertain input. The target is the user's **correction effort**, not the error rate. For each stretch of speech Shruti picks the cheapest action: write it, show a visible gap, ask again, listen again, or wait.

### 8.2 Corrections to §7

| §7 claim | Correction |
|---|---|
| Nobody has published Hinglish numbers for the base | A community repo reports 56% word error with Hindi pinned and 42% on automatic, on 1,036 clips. With Hindi pinned, 0% of output words are Roman; the references have 40%. Base outputs inferred; not the standard benchmark. |
| Kill rule: Hinglish error above 30% | Judge on a script-neutral error rate first. Raw error fails on script alone. |
| Second pass from one model | Each lookahead is a separate exported model. A second pass needs a second model loaded and a learned trigger. Demoted. |
| GRPO for Shruti Tiny | For Hindi it made error slightly worse (27.0 → 28.3) and the student was not a streaming model. An experiment only. |
| Supertonic 3 as a Hindi voice | Excluded: its licence bars use "for administration of justice". |
| Round-trip test returns the input | Only through the vocabulary; 91 of 130 test words have several spellings. |
| The Hinglish teacher needs a data centre | It lists a single 48 GB or 80 GB GPU. |

### 8.3 Engine additions

- **Correction cost** as the measure, the trigger and a possible reward.
- **Type to fix, across scripts:** typing `va` finds वार्ष्णेय among the considered words. Shruti as a system input method.
- **Checks already in Indian life:** PAN, GSTIN, PIN codes, weekday against date, figures against words.
- **Numbers:** a mod-97 check, and read-back in words plus digits in Hindi and English. Of 4,950 pairs from 0 to 99, 117 sound close; the two digit codes together separate all of them (computed from a hand-made sound table).
- **Honest confidence:** per-word quality scores recalibrated like DNA sequencers, kept honest by random spot-checks of uncorrected words.
- **From stenography:** a visible gap with raw sounds when unsure; word lists scoped to one case.
- **Repair:** ask only for the doubtful word; Hindi spell mode "क से कमल".
- **Second author:** late fixes arrive as tracked changes.

### 8.4 Three warnings

1. Highlighting doubtful words did not speed correction in a 2001 study.
2. People miss about half of errors when they only listen.
3. An uncorrected word is not proof it was right.

### 8.5 First measurements

1. Script-neutral error of the base on your own audio.
2. Whether the right word is among the alternatives. Type-to-fix, scoped vocabulary and the lattice store all depend on it.
3. The share of Hindi errors that are vowel length.

## 9. Third round of updates, 2026-11-29 – 2026-12-01 (Bidirectional Full-Duplex, System-One Decisions, Dual-Brain Execution & Edge Efficiency)

Supersedes §5 item 7 ("Native full duplex: not planned") and the strict no-borrowed-weights ban in `lipi` ADR-0004 (now marked superseded).

- **Unified 48 kHz Master Clock (`lipi` Art. 21), Zone 1 DSP & 24 kHz PBFDAF Front Door:** Canonical `SampleIdx` runs on a **48 kHz master clock** (exact integer ratios: `24 kHz` bus = `÷2`, `16 kHz` ASR = `×2/3`, `10 ms` timestamps = `480` samples, `160 ms` Jev streaming = `7,680` samples, `7.5 Hz` duplex = `6,400` samples) with **<2 ms CPU PBFDAF FFT echo cancellation** before branching into Lane 2A (dictation) or Lane 2B (full-duplex). Deterministic DSP feature extraction (resampling, framing, FFT, log-mel filterbank) sits on the **Zone 1** side of the boundary; the neural audio encoder begins **Zone 2**.
- **Native full-duplex at 7.5 Hz (`Haru-4B` architecture) + 1-Day Indic Codec Probe:** `higurashi-ai/Haru-4B` (Apache-2.0, Nov 2026) proves native bidirectional speech on local Apple Silicon at **~65 ms end-to-end latency** using 24 kHz continuous 64-dim audio latents at **7.5 Hz** (~133 ms/frame), element-wise summed user/model/text streams, and a **1-step MeanFlow MLP audio head**. *Gate:* run a 1-day probe testing 7.5 Hz continuous codec fidelity on Hindi retroflexes, aspirates, and nasalization before committing to Lane 2B training.
- **Owned Voice JEV `<decide>` Head (Apache-2.0, MIT Recipe) + Voice-to-Mask Bridge:** Adopt the `Qwen-Audio-Jev` (`arXiv:2610.21614`, MIT code; **never** their `CC BY-NC-SA 4.0` weights) single-pass `<decide>` decision head—3 small affine heads (**`Choice`** $d\to 64$, **`Noul`** $d\to 1$, **`Score`** $d\to 10$ expected ordinal rating) quantised directly to `BasisPoints(i32)` advisory `Claim`s for `lipi-core`. Powers (1) **enrolled-speaker consent `Noul`** for offline Divyangjan voice banking (mismatch drops to `Ask`), (2) **160 ms (`7,680` samples @ 48 kHz) streaming turn-taking / barge-in** with incremental KV state alongside `Kuroko`, (3) **TTS quality `Score` pre-filter** before human listening tests, and (4) **Voice-to-Mask** audio-visual grounding with `aKriti` (`Qwen4-35B-A3B`). Also adopt the **Cohere `Transcribe 2.0` / `Nano` (Apache-2.0, 0 Indian langs → architecture only)** FastConformer + dual encoder Bayes-risk CTC/BCE **10 ms (`480` samples @ 48 kHz) timestamp heads** and HushBench **0.00% silence-hallucination** training discipline for Lane 2A Indic/Hinglish STT. **Verbatim-as-Evidence Rule:** Always store the **verbatim** transcript as immutable evidence and treat **"clean"** (edited/punctuated/re-rendered) text strictly as a derived view. **License & Courtroom Hygiene:** Never ship `CC BY-NC` / `CC BY-NC-SA` weights or emotion profiling in courtrooms.
- **Dual-brain foreground/background architecture + hardened turn-taking protocol (Qwen-Audio-3.1-Live + RightNowAI `duplex-v0` + Sophon-Realtime):** The **foreground voice model** handles live turn-taking using **4-way single-token decisions** (`finished / still-talking / backchannel / thinking`), **speculative silent starts** (withdrawn unheard if the caller continues), **240 ms barge-in with exact spoken-word history truncation**, and **short spoken lead-ins** (~1.2 s quiet) while a **configurable background reasoning model** (Kriti / Vinti / DOKEY) runs slow multi-step planning, document lookups, and tool calls via `delegation.created` → `commentary.append` / `thinking.append`. Sophon-Realtime's 4B vs 32B benchmarks (VoiceBench 62.4 vs 82.8; Big Bench Audio 44.3% vs 81.8%; 4B cannot tool-call) confirm keeping reasoning and tool execution in Kriti.
- **Hardened runtime invariants (2026-12-01):**
  1. *Strict read-only barrier during speculative execution:* allow KV prefill and draft text; forbid mutating tool calls until `committed`.
  2. *Barge-in history truncation:* trim unspoken LLM output from conversation history at the exact playback stop point.
  3. *LoRA-safe LCP prefix KV-cache:* per-user cache on Bolio; isolate Personal LoRA to upper layers or trie biasing on multi-user Vinti servers.
  4. *Pre-TTS text normalization:* strip Markdown, bullets, URLs, and raw symbols before local TTS speaks.
  5. *Gated build order:* lock `lipi-core` contracts and prove Lane 2A dictation before activating Lane 2B full-duplex; instrument weights, KV/activations, ring buffer, and trie memory separately.
  6. *Vinti Courtroom Compliance Gate:* hard config/compile gate disabling emotion or paralinguistic profiling inside courtrooms.
- **Standardized 3 Compute Tiers (`lipi` Art. 27):** **Edge / Small** (phones, WASM, LibreOffice, DOKEY), **Balanced / Desktop** (Apple Silicon Bolio + 15-min personal LoRA + 0.5B–1B duplex), **Accurate / Server** (workstations & Vinti court nodes, Haru-4B-class Indic duplex).
- **All 22 Scheduled Indian Scripts via Unicode:** Generate akshara segmentation from **Unicode `Indic_Syllabic_Category` + UAX #29** across all 22 scheduled scripts (replacing the earlier 9-script scope).
- **10KILOMIND edge memory-bandwidth levers (Nov 2026):** Adopt **8-bit per-head KV cache**, **precomputed system-prompt KV cache**, and **vocabulary output-head pruning** (~39% fewer output-layer reads).
- **15-minute personal-voice & courtroom adapters (2026-12-01):** Ship a 1-click free Colab GPU LoRA recipe (~15–30 MB personal adapter trained on 10–20 min of one speaker's Hinglish voice) for **Bolio** and per-judge / per-steno local adapters for **Vinti** courtrooms.
- **Locked Primary Reasoning Backbone (`Qwen4-35B-A3B`, Updated 2026-12-07):** `Qwen4-35B-A3B` (Apache-2.0, ~3B active + 20.5B CPU-mmapped n-gram table, native vision + text, no native audio) is the locked primary reasoning backbone across `aKriti` and `Shruti`'s background brain; `Shruti` supplies the speech front end (Lane 2A Indic/Hinglish STT/TTS first, Lane 2B `Haru`-style continuous-latent duplex gated behind the 1-day Indic codec probe). `Gemma 4 E2B/E4B` (Apache-2.0) remains a small edge speech-capable benchmark reference only. `lipi-core` stays strictly UTF-8 model-agnostic.
- **NVIDIA AutoFA & Plato's Key Boundary (Added 2026-12-02):** Use [NVIDIA AutoFA](https://github.com/NVIDIA/AutoFA) to generate reusable Python failure detectors from Hinglish eval rollouts; treat *Plato's Key* closed-form orthogonal rotations strictly as a cheap warm-start diagnostic before fine-tuning, never shipped raw.
- **Fused own-code + `CREDITS.md` attribution:** Implement minimal, fused Rust + PyTorch logic directly behind `ShrutiTranscript` with every upstream paper and project credited in `CREDITS.md` / `NOTICE`. Exact checkpoints remain pluggable until benchmark bake-off.
- **R&D Backlog (Deferred — Post-v1):** BITCOS/ternary packing, Cartesia H-Net dynamic byte/audio chunking, `e-means` codebook clustering, and Inkling looped-depth browser models remain parked until Lane 2A dictation ships.
