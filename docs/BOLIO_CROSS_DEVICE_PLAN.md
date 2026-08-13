# Bolio Cross-Device Product Plan

Related full-duplex specifications:

- `FULL_DUPLEX_ARCHITECTURE_AND_PLAN.md`
- `DUPLEX_SESSION_SPEC.md`
- `FULL_DUPLEX_RESEARCH_REFERENCE_MAP.md`

## Product boundary

Bolio is the user-facing product built on Shruti.

- Shruti owns speech models, inference runtimes, streaming transcription, timestamps, confidence, language metadata, and speaker-label primitives.
- Bolio owns recording, note organization, live transcript UX, search, exports, optional encrypted synchronization, and application integrations.
- aKriti may consume a Shruti transcript or a Bolio note as a document artifact, but it does not own speech recognition.

The existing browser implementation remains useful as a migration client and source of interaction lessons. It has no privileged architectural status: every client consumes the same contracts and shared application core.

## Product surfaces

| Surface | Primary job | Initial model tier |
| --- | --- | --- |
| Desktop app | Meetings, interviews, lectures, searchable notes, and system-wide dictation | Shruti Small |
| Android/iOS app | Pocket recorder, live transcription, and quick voice notes | Shruti Tiny |
| Web/browser client | Dictation, note capture, and editable-field integration where supported | Shruti Tiny or local companion |
| LibreOffice integration | Dictation, commands, transcript-to-document, and table filling | Shruti Tiny or Small |
| Workstation/on-prem service | Long recordings, multilingual work, and higher-accuracy batch transcription | Shruti Core |
| Synchronization interface | Optional encrypted note access and device convergence; not an inference requirement | Device-independent |

## Architectural contract

```text
microphone / audio file / system audio with consent
                    |
             platform capture adapter
                    |
       resample + VAD + bounded audio chunks
                    |
            Shruti runtime adapter
                    |
       partial and committed transcript events
                    |
             ShrutiTranscript
                    |
        Bolio shared application core
         /          |          \
      notes       exports    integrations
       |                         |
 optional E2EE              browser / LibreOffice
 device sync                desktop / mobile
```

Bolio clients must consume the versioned `ShrutiTranscript` contract. No client should parse model-specific output directly.

Continuous conversational clients additionally consume `ShrutiDuplexSession`. Partial transcripts, floor evidence, synthesis, and delegation remain event streams; only committed transcript and finalized action events enter authoritative history.

## End-to-end interaction classes

Bolio supports three distinct interaction classes. They must not be collapsed into one opaque agent call.

### 1. Dictation

```text
microphone
  -> Shruti partial transcript for live feedback
  -> Shruti committed transcript
  -> Bolio normalization preview when required
  -> insert text at the user-selected destination
```

### 2. Notes and meetings

```text
recording
  -> timestamped ShrutiTranscript
  -> user corrections and optional speaker labels
  -> Bolio note
  -> explicitly derived summary, action items, tags, and exports
```

Derived notes never replace the source transcript.

### 3. Application and document actions

```text
spoken request
  -> Shruti committed transcript
  -> Bolio request envelope
  -> active-application capability and selected-context snapshot
  -> Kriti/action planner
  -> grounded proposed patch
  -> preview and user confirmation
  -> native application adapter
  -> result, undo handle, and provenance record
```

For LibreOffice, aKriti may provide structured source-document context and Kriti may propose the action. The LibreOffice bridge remains the authority that validates capabilities, previews the exact patch, applies it through native APIs, and reports the result.

Example bounded workflows:

- insert committed speech at the Writer cursor;
- convert a spoken list into previewed Writer headings or a table;
- map dictated expense fields into previewed Calc rows;
- extract selected PDF fields through aKriti and propose a Calc import;
- rewrite selected text while preserving the original and showing a diff;
- create presentation notes or slide-outline content without silently changing slides.

## Shared core and platform adapters

Use a shared, portable application core for:

- transcript and note schemas;
- event ordering and partial-to-committed reconciliation;
- local database migrations;
- search indexing;
- export generation;
- encryption and synchronization records;
- model-package discovery and capability negotiation.

Rust is a strong candidate for this core because it can serve desktop, mobile, native host, and WebAssembly targets. This is a candidate to validate, not a commitment made for fashion. Audio capture, background execution, permissions, secure storage, and platform speech acceleration should remain native adapters.

Suggested shells:

- desktop: native shell or Tauri-style thin shell around the shared core;
- Android: Kotlin and platform audio/lifecycle APIs;
- iOS/macOS: Swift and platform audio/background APIs;
- web/browser: TypeScript client plus local companion where required, with WebGPU/WASM only after measured feasibility;
- LibreOffice: extension/sidebar communicating with a local Bolio/Shruti service through a narrow authenticated IPC API.

## Local-first data model

Every recording and transcript lives locally by default.

```text
Recording
  -> immutable audio artifact or user-selected no-audio-retention mode
  -> one or more versioned ShrutiTranscript runs
  -> user edits preserved separately from model output
  -> derived BolioNote
  -> optional summary, action items, tags, and document exports
```

Required distinctions:

- raw model transcript versus user-corrected transcript;
- verbatim text versus normalized text;
- partial text versus committed text;
- inferred speaker label versus user-confirmed speaker identity;
- source transcript versus generated summary;
- local-only data versus sync-eligible data.

## Correction and improvement loop

Bolio corrections are product data first and training data only after separate consent.

```text
model transcript
  -> user correction
  -> immutable correction event
  -> local terminology and replacement assistance
  -> optional consented, de-identified contribution package
  -> offline Shruti evaluation/training candidate
  -> held-out evaluation and human approval
  -> versioned model release
```

Live applications must never update model weights, prompts, normalization rules, or confidence thresholds silently. Every promoted Shruti package records its data lineage, model version, runtime compatibility, evaluation report, and rollback target.

Optional synchronization must be end-to-end encrypted and explicitly enabled. A cloud account must not be required for local recording or transcription.

## Cross-device capability negotiation

Clients must select behavior from measured device capability, not only operating-system names.

```json
{
  "device_profile": {
    "runtime": "coreml | litert | onnx | mlx | cuda | webgpu | cpu",
    "memory_budget_mb": 2048,
    "sustained_realtime_factor": 0.62,
    "background_capture": true,
    "supported_tiers": ["zero", "tiny"],
    "supported_languages": ["en", "hi"],
    "speaker_diarization": false
  }
}
```

The app should download only a compatible model package and expose unsupported capabilities honestly.

## LibreOffice interaction

Bolio should support four progressively riskier actions:

1. **Dictate**: insert committed transcript at the current cursor.
2. **Structure**: convert a selected transcript into headings, lists, minutes, or a table through a preview.
3. **Extract**: map spoken or recorded fields into Writer or Calc using a schema and a preview.
4. **Act**: execute voice-requested edits only after showing the exact proposed document patch.

Shruti performs speech recognition. Kriti/aKriti may interpret document intent or produce a grounded edit proposal. LibreOffice remains the authority that previews and applies the edit.

Each proposed action must contain:

```json
{
  "request_transcript_refs": ["seg_0008"],
  "document_context_refs": [],
  "operation": "insert | replace | structure | populate_cells | import_fields",
  "target": {},
  "preview": {},
  "risk": "low | medium | high",
  "requires_confirmation": true,
  "undo_contract": {},
  "planner_version": "",
  "adapter_version": ""
}
```

Raw model reasoning is not an audit artifact. The useful audit surface is the committed request, selected context, evidence references, proposed operation, visible diff, approval, application result, and versions involved.

## Speaker handling

Speaker diarization is a separate pipeline from speech recognition.

- Phase one may label `speaker_0`, `speaker_1`, and so on.
- Bolio may let users rename those labels.
- Voice identity must not be inferred or persisted without explicit consent.
- Diarization error rate must be measured independently from word error rate.

## Safety and consent

- Always display an unambiguous recording indicator.
- Require platform permissions and obey background-recording rules.
- Never disguise Bolio as a hidden meeting participant or covert recorder.
- Provide one action to delete audio, transcripts, derived notes, and synchronization records.
- Keep model, runtime, normalization, and summarization versions in provenance.
- Do not train on user recordings unless the user separately opts in to a clearly described contribution flow.

## Chronological delivery plan

### Phase 0: Establish cross-device contracts

- Define shared recording, session, note, transcript, export, capability, and synchronization schemas.
- Introduce a `SpeechRuntime` interface between every Bolio client and recognition.
- Wrap the historical browser speech path as a temporary compatibility adapter.
- Store every recognition result in `ShrutiTranscript` form.

Exit: Bolio has platform-neutral contracts and no product capability is defined only by the browser client.

### Phase 1: Desktop local proof

- Build a local desktop capture and transcription loop behind `SpeechRuntime`, beginning with a fixture runtime and then Shruti Zero/Tiny.
- Add recording history, transcript correction, local search, TXT/Markdown/PDF export, and no-account operation.
- Add one global push-to-talk path with explicit destination and reversible insertion.
- Measure real-time factor, memory, battery/thermal behavior, partial stability, CER, WER, and corrections per 1,000 words.

Exit: one supported laptop can transcribe offline faster than real time, insert committed text dependably, and publish reproducible quality and device measurements.

### Phase 2: LibreOffice lane

- Add local authenticated IPC.
- Implement cursor dictation and selected-audio transcription.
- Add previewed conversion of transcripts into Writer structure and Calc rows.
- Preserve undo, source provenance, and user approval.

Exit: Bolio can safely insert speech and complete one structured Writer or Calc workflow without cloud inference, with an exact preview, approval record, result, and undo path.

### Phase 3: Mobile clients

- Implement native microphone, interruption, background, and lifecycle handling.
- Package Shruti Tiny for the selected mobile runtime.
- Add offline notes, transcript correction, export, and explicit model downloads.
- Profile sustained sessions rather than short benchmark bursts.

Exit: a supported phone records and transcribes a realistic session locally without thermal or memory failure.

### Phase 4: Optional encrypted synchronization

- Define an append-only synchronization log for notes, edits, and deletion tombstones.
- Encrypt content before it leaves the device.
- Handle concurrent edits and model-generated derivatives without overwriting user text.

Exit: two devices converge without the server learning transcript contents.

### Phase 5: Meetings and multilingual work

- Add diarization, speaker relabeling, code-switch-aware transcription, and long-session indexing.
- Generate summaries and action items as explicitly derived artifacts.
- Allow Shruti Small/Core processing on a user-owned workstation or institutional server.

Exit: meeting notes are traceable to timestamped transcript evidence and uncertain speakers/text remain reviewable.

### Phase 6: Broader actions and accessibility

- Add voice navigation and document commands behind preview/confirmation gates.
- Add optional TTS through a separate future synthesis component rather than coupling it to the ASR model.
- Evaluate accessibility workflows with real users.

Exit: actions are measurable, reversible, permissioned, and do not weaken local privacy.

## Product and monetization boundary

Keep the core local transcription path and LibreOffice integration broadly available. Sustainable paid surfaces can include encrypted multi-device synchronization, team administration, managed model distribution, enterprise/on-prem support, and specialized language/domain packs.

Do not monetize by uploading private recordings for advertising or by making basic deletion and export paid features.

## Naming decision

`Shruti` is the speech intelligence family. `Bolio` is the cross-device product users interact with. This separation is clearer and more durable than naming each platform client as a separate product.
