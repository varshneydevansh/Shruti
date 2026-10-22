# ShrutiTranscript Specification

ShrutiTranscript is the owned interchange format between models, runtimes, review UIs, Bolio, LibreOffice, and future meeting applications.

## Minimum object

~~~json
{
  "shruti_transcript_version": "0.1",
  "session_id": "shruti_...",
  "audio": {
    "artifact_id": "audio_...",
    "sha256": "...",
    "sample_rate_hz": 16000,
    "channels": 1,
    "duration_ms": 0
  },
  "capture": {
    "device_class": "desktop | mobile | browser | imported",
    "input_kind": "microphone | system_audio | audio_file",
    "consent_indicator_shown": true,
    "retention": "retain | delete_after_transcription | user_managed"
  },
  "segments": [
    {
      "segment_id": "seg_0001",
      "start_ms": 0,
      "end_ms": 1200,
      "speaker_id": null,
      "language": "hi",
      "script": "Devanagari",
      "text_verbatim": "",
      "text_normalized": null,
      "confidence": 0.0,
      "state": "partial",
      "revision_of": null,
      "alternatives": [],
      "language_spans": [],
      "word_timings": [],
      "confidence_calibration_id": ""
    }
  ],
  "model": {
    "tier": "zero",
    "model_id": "",
    "checkpoint_sha256": "",
    "runtime": "",
    "precision": "",
    "package_sha256": "",
    "normalizer_version": ""
  },
  "history": [
    {
      "event_id": "evt_...",
      "event_type": "commit | normalize | human_correct | speaker_relabel | export",
      "target_refs": ["seg_0001"],
      "before": null,
      "after": null,
      "created_at": "",
      "actor": "shruti | bolio | human",
      "version": ""
    }
  ],
  "privacy": {
    "local_only": true,
    "recording_consent_recorded": false,
    "training_eligible": false
  }
}
~~~

## Invariants

- Original audio hash never changes.
- Partial and committed segments are distinct.
- Normalized text never overwrites verbatim text.
- Speaker ID means cluster identity, not a legal/person identity.
- Human corrections preserve previous model output in history.
- Training eligibility is explicit and defaults to false.
- A committed segment ID remains stable; later corrections are new history events.
- Language and script may vary within a segment and are represented by spans when code-switching occurs.
- Confidence values identify their calibration policy and model/runtime version.
- Application requests and document actions reference committed segment IDs; they do not become transcript truth.
- Deleting retained audio does not erase transcript provenance that no longer requires the audio artifact; the artifact is marked deleted rather than fabricated as present.

## Consumer views

The same transcript may be rendered through different explicit views:

- `model_verbatim`: original committed model text;
- `model_normalized`: punctuation, casing, and inverse-text-normalization output;
- `human_corrected`: latest accepted human correction;
- `application_used`: exact text or segment references used for an insertion or action.

Consumers must request a view deliberately. No API may silently substitute normalized or corrected text for model-verbatim evidence.

## Proposed research extension: typed form evidence

Date: 2026-10-18. Status: design proposal; the minimum `0.1` object above is unchanged. No serializer, migration or consumer support is implemented by this note.

See [Indic Evidence and Adaptive Compute](INDIC_EVIDENCE_AND_ADAPTIVE_COMPUTE_RESEARCH_PLAN.md). A future version may attach typed interpretation candidates to existing segment/span identities:

| Proposed information | Requirement |
|---|---|
| Source span and revision | Reference audio timing plus the exact verbatim segment revision; declare text offset units |
| Spoken and written forms | Preserve separately; presentation must not overwrite model output or human correction |
| Entity type and exact value | Number, amount, date, unit, identifier or cell address; decimal strings/integer scale where needed |
| Support and alternatives | Explicit acoustic/text support versus context inference; preserve competing/null candidates |
| Normalization decision | Required, preserve literal, ambiguous or unsupported, with rule/lexicon version |
| Calibration and model identity | Record score kind and calibration revision; absence of calibration is not a probability |
| Application proposal | Reference committed evidence and action policy separately; a typed cell address is not permission to edit |

Critical example: a phrase denoting 125000 must not acquire a currency solely because a presentation rule prefers money formatting. Wrong document vocabulary must not overwrite a different name that was actually spoken.

Keep partial/committed state distinct from interpretation certainty. A later typed correction is a new history event, not a silent mutation of the source transcript. Repeated model agreement is not independent evidence.

Raw audio may have been deleted according to the retention policy. A surviving hash/reference must then record that evidence is unavailable for replay, rather than pretending a verifier reread it. Training eligibility stays false by default and is separate from permission to retain or display a correction.

## Decision observations and transformation profile, 2026-10-22

Status: proposed companion design; the minimum `0.1` object remains unchanged. [Shared Local Decision v0](SHARED_DECISION_CONTRACT_V0.md) is not an implemented serializer or migration.

A future versioned adapter binds observations to exact audio/segment revision, original-sample interval and conversion map, ordered candidate hash, frontend/decoder/precision, context scope, calibration and evidence availability. No undocumented required field is added to existing consumers.

The illustrative legacy confidence field is not automatically a correctness probability. Empty calibration metadata is not calibrated evidence. Source availability, sufficiency, normalized scores, policy abstention and human confirmation are distinct.

| Operation | Requirement |
|---|---|
| Stable display | Runtime/UI assessment, not a new guaranteed `0.1` state or commitment |
| Recognition repair | Acoustic support, alternatives and explicit before/after revision; new candidates require actual source reread |
| Formatting | Separate punctuation/casing view with version; evaluate meaning changes |
| Spoken-to-written rendering | Exact value/unit, permitted forms and source spans; no unsupported inferred currency |
| Rewriting | Explicit requested mode, not silent transcription |
| Insertion/action | Exact used view/revision plus separate target, permission, preview and undo policy |

A commit/wait/replay outcome is not acoustic truth or document permission. Committed IDs remain stable; later corrections preserve prior model text. Deleted/expired/withheld audio is explicitly unavailable, not claimed as replayed from a hash. Corrections/logs stay non-training-eligible without separate consent/curation.
