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
