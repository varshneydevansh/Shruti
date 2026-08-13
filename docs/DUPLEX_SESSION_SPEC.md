# ShrutiDuplexSession Specification

`ShrutiDuplexSession` is the owned interchange contract for continuous audio, transcript, conversational floor state, synthesis, and asynchronous delegation. It references `ShrutiTranscript`; it does not replace it.

## Minimum object

~~~json
{
  "shruti_duplex_version": "0.1",
  "session_id": "duplex_...",
  "started_at": "",
  "mode": "local | remote | cross_device",
  "state": "IDLE",
  "device_profile": {
    "capture_runtime": "",
    "recognition_runtime": "",
    "synthesis_runtime": "",
    "input_route": "",
    "output_route": "",
    "sample_rate_hz": 16000,
    "frame_duration_ms": 10
  },
  "streams": {
    "microphone": {"stream_id": "mic_...", "clock_id": "clock_..."},
    "render_reference": {"stream_id": "render_...", "clock_id": "clock_..."},
    "assistant_output": {"stream_id": "out_...", "clock_id": "clock_..."}
  },
  "transcript_ref": "shruti_...",
  "speculative_view": {
    "revision": 0,
    "partial_segment_refs": [],
    "provisional_floor_owner": "none | user | assistant | overlap",
    "confidence": 0.0
  },
  "authoritative_view": {
    "revision": 0,
    "committed_segment_refs": [],
    "message_refs": [],
    "action_refs": []
  },
  "events": [],
  "component_versions": {},
  "privacy": {
    "local_only": true,
    "recording_consent_recorded": false,
    "training_eligible": false
  }
}
~~~

## Event envelope

~~~json
{
  "event_id": "evt_...",
  "sequence": 0,
  "monotonic_time_ms": 0,
  "wall_time": "",
  "type": "",
  "source": "audio_frontend | shruti_asr | turn_predictor | floor_manager | synthesis | bolio | delegation | human",
  "payload": {},
  "caused_by": [],
  "component_version": ""
}
~~~

Required event families:

- `audio.route_changed`;
- `audio.quality`;
- `audio.overrun`;
- `transcript.partial`;
- `transcript.committed`;
- `transcript.corrected`;
- `turn.evidence`;
- `floor.transition`;
- `synthesis.queued`;
- `synthesis.started`;
- `synthesis.cancel_requested`;
- `synthesis.cancelled`;
- `synthesis.completed`;
- `delegation.requested`;
- `delegation.progress`;
- `delegation.cancelled`;
- `delegation.completed`;
- `action.previewed`;
- `action.approved`;
- `action.rejected`;
- `action.applied`;
- `action.undone`;
- `session.compacted`;
- `session.handoff_started`;
- `session.handoff_completed`;
- `session.error`;

## Turn evidence

~~~json
{
  "evidence_id": "turn_...",
  "window_start_ms": 0,
  "window_end_ms": 0,
  "signals": {
    "user_speech_probability": 0.0,
    "future_user_activity_probability": 0.0,
    "assistant_echo_probability": 0.0,
    "double_talk_probability": 0.0,
    "semantic_completion_probability": 0.0,
    "intentional_interruption_probability": 0.0,
    "backchannel_probability": 0.0,
    "speech_directed_at_system_probability": 0.0
  },
  "decision": "listen | wait | respond | continue_speaking | backchannel | interrupt | abstain",
  "confidence": 0.0,
  "supporting_transcript_refs": [],
  "policy_version": ""
}
~~~

## Floor transition

~~~json
{
  "from": "SPEAK",
  "to": "INTERRUPTED",
  "reason": "intentional_user_interruption",
  "evidence_refs": ["turn_..."],
  "cancel_synthesis_refs": ["speech_..."],
  "policy_version": ""
}
~~~

## Synthesis request

~~~json
{
  "synthesis_id": "speech_...",
  "text_artifact_ref": "text_...",
  "voice_profile_ref": "voice_...",
  "priority": "acknowledgement | response | warning",
  "interruptible": true,
  "deadline_ms": 0,
  "generated_audio_ref": null,
  "runtime_version": ""
}
~~~

## Delegation request

~~~json
{
  "delegation_id": "delegate_...",
  "transcript_refs": [],
  "context_snapshot_ref": "context_...",
  "capability": "",
  "deadline_ms": 0,
  "cancellable": true,
  "requires_confirmation": false,
  "status": "queued | running | completed | cancelled | stale | failed"
}
~~~

## Invariants

- Event sequence numbers are monotonically increasing within one session.
- Monotonic media time, not wall time, orders realtime events.
- Partial transcript events never become authoritative without a commit event.
- Human corrections do not rewrite the original committed model output.
- The speculative view may be revised; the authoritative view is append-oriented.
- Synthesis cancellation never deletes microphone or transcript evidence.
- A delegation result is rejected as stale when its request context has been superseded.
- Tool and document actions reference committed transcript segments.
- Consequential actions cannot transition to `applied` without the required approval event.
- Raw chain-of-thought is not stored as provenance.
- Training eligibility defaults to false and is independent from recording consent.
- Audio deletion is represented explicitly; deleted artifacts are not reported as present.

## Replay requirement

Given timestamped input audio, render-reference audio, component versions, policies, and deterministic fixture adapters, the session harness must reproduce:

- transcript event ordering;
- floor transitions;
- synthesis cancellation decisions;
- delegation lifecycle;
- authoritative message/action history.

Model sampling may prevent byte-identical generated speech, but all nondeterminism must be declared.

