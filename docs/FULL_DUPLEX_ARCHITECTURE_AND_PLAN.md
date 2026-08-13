# Shruti Full-Duplex Architecture and Plan

## 1. Objective

Shruti and Bolio should support continuous local voice interaction in which the system can keep listening while it speaks, react to intentional interruption, avoid reacting to simple acknowledgements or background speech, and delegate slower work without stopping the media loop.

The target is not one monolithic voice model. The target is an owned, measurable system with replaceable components and explicit evidence:

~~~text
continuous acoustic evidence
  -> Shruti recognition and turn evidence
  -> Bolio conversational floor control
  -> separate streaming synthesis
  -> asynchronous Kriti/aKriti/application delegation
~~~

Shruti begins as speech recognition. Speech synthesis is a separate future capability family. Bolio owns the live product session. Kriti and aKriti remain outside the realtime acoustic authority.

## 2. Product behavior

A mature Bolio duplex session should be able to:

- begin listening with an unambiguous recording indicator;
- show provisional speech immediately and commit stable transcript segments;
- speak while continuing to process microphone audio;
- remove or suppress the system's own rendered speech from microphone input;
- stop or redirect speech when the user intentionally interrupts;
- distinguish interruption from backchannels, hesitation, background speech, and speech directed at another person;
- keep short conversational acknowledgements on the realtime path;
- delegate document understanding, reasoning, search, and application operations asynchronously;
- return tool results without freezing capture or playback;
- preserve an authoritative transcript and action record separately from the speculative live view;
- operate locally without requiring an account or network connection for core supported capabilities.

## 3. Non-goals

- Do not claim native full duplex when the implementation only stops TTS after VAD fires.
- Do not let generated speech replace the committed acoustic transcript.
- Do not place PDF extraction, search, document actions, or network requests on the realtime media thread.
- Do not treat fluent output as evidence that uncertain input was recognized correctly.
- Do not expose private chain-of-thought as an audit artifact.
- Do not apply LibreOffice edits without a visible patch and the required confirmation.
- Do not train on user recordings without separate, explicit consent.

## 4. Duplex maturity levels

### D0: Streaming recognition

~~~text
audio -> partial transcript -> committed transcript
~~~

The system listens continuously but does not produce conversational speech.

### D1: Interruptible turn-based voice

~~~text
streaming ASR
  + acoustic activity detection
  + end-of-utterance prediction
  + local reasoning
  + streaming synthesis
  + immediate playback cancellation
~~~

The system responds after a predicted turn boundary. The user can interrupt output. This is barge-in capable, not native full duplex.

### D2: Engineered full duplex

~~~text
continuous ASR while synthesis is active
  + acoustic echo cancellation
  + future voice-activity prediction
  + semantic floor prediction
  + explicit conversation state machine
  + asynchronous delegation
~~~

This level supports simultaneous capture and playback, learned or deterministic floor arbitration, and most practical continuous-voice behavior without a unified speech-to-speech model.

### D3: Native full-duplex speech model

~~~text
continuous user-audio stream
  + simultaneous assistant-audio token stream
  + shared causal temporal state
  + learned pause, interruption, overlap, and backchannel behavior
~~~

This level requires synchronized dual-channel conversational data and substantially more compute than Shruti Zero/Tiny development.

### D4: Speech-language-action model

~~~text
user audio channel
  + assistant audio channel
  + rate-limited structured action channel
~~~

Planning and tool calls can occur while speech continues. For Bolio, emitted actions remain proposals and must pass application policy, preview, confirmation, and undo gates.

## 5. System architecture

~~~text
microphone -------------------------------+
  |                                      |
  v                                      |
capture adapter                          |
  |                                      |
  v                                      |
audio frontend <---- rendered audio reference
  |  AEC / NS / AGC / resampling / drift control
  |
  +--> Shruti streaming ASR
  |      | partial and committed transcript
  |      v
  |    ShrutiTranscript
  |
  +--> Shruti turn predictor
         | acoustic and semantic floor evidence
         v
      Bolio floor manager <---------- tool/delegation guidance
         |             |
         |             +--> delegation router
         |                    |
         |                    +--> Kriti reasoning
         |                    +--> aKriti document context
         |                    +--> LibreOffice/tools
         |
         +--> synthesis scheduler
                  |
                  v
          Shruti Synthesis or owned compatible runtime
                  |
                  v
              speaker output
~~~

## 6. Realtime media path

The realtime path must remain bounded and non-blocking.

Required components:

1. Platform capture callback.
2. Timestamped input and render-reference ring buffers.
3. Sample-rate and channel normalization.
4. Acoustic echo cancellation.
5. Residual echo detection and suppression.
6. Noise suppression and automatic gain control where enabled.
7. Voice activity and overlap evidence.
8. Shruti streaming acoustic encoder and decoder state.
9. Turn predictor.
10. Floor manager.
11. Bounded synthesis queue and cancellation path.

Rules:

- No disk access, network access, model loading, document parsing, or large allocation occurs on the audio callback.
- Each queue has an explicit capacity and overflow policy.
- Audio frames carry monotonic timestamps.
- Capture and playback clock drift is measured and compensated.
- A slow consumer drops or degrades according to policy rather than accumulating unbounded latency.
- Playback cancellation does not discard microphone evidence.

## 7. Audio frontend

Full duplex requires the system to distinguish the user's speech from its own speaker output.

~~~text
microphone signal = user + rendered assistant echo + room noise
~~~

The frontend therefore needs:

- render-reference capture;
- delay estimation;
- adaptive echo filtering;
- nonlinear or residual echo suppression;
- double-talk detection;
- noise suppression;
- gain control;
- clipping and packet-loss indicators;
- route-change handling for headset, speaker, Bluetooth, and external microphone paths.

The frontend must expose quality evidence to the floor manager:

~~~json
{
  "echo_return_loss_db": 0.0,
  "residual_echo_probability": 0.0,
  "double_talk_probability": 0.0,
  "speech_probability": 0.0,
  "clipping": false,
  "input_route": "speakerphone",
  "capture_render_delay_ms": 0
}
~~~

The recognizer must not silently compensate for an unreliable audio frontend by hallucinating clean text.

## 8. Turn prediction

Turn management combines multiple independent signals:

### Acoustic evidence

- current and projected voice activity;
- pause duration;
- pitch and energy trajectory;
- speaking-rate change;
- overlap and double-talk evidence;
- backchannel-like duration and prosody;
- residual echo probability.

### Linguistic evidence

- partial transcript stability;
- syntactic or semantic completeness;
- discourse markers;
- question completion;
- correction, negation, dissatisfaction, or topic-switch language;
- whether speech appears directed at the system.

### Context evidence

- whether Bolio is listening, thinking, speaking, or waiting;
- whether an application action is pending confirmation;
- whether the latest assistant output invited a short answer;
- whether a tool result is pending;
- user-configured response style and accessibility timing.

The first implementation should use an ensemble of a small acoustic future-activity predictor, transcript-based semantic classifier, deterministic timing rules, and calibrated abstention. Native learned arbitration can be evaluated later.

## 9. Floor state machine

Required states:

| State | Meaning |
| --- | --- |
| `IDLE` | Session active but no one currently holds the floor |
| `LISTEN` | User appears to hold the floor |
| `WAIT` | Possible pause or incomplete utterance; defer commitment |
| `THINK` | A response/delegation is being prepared while capture continues |
| `SPEAK` | Assistant output is active and no substantive user interruption is detected |
| `DUAL` | Both channels contain meaningful simultaneous activity |
| `INTERRUPTED` | Assistant output is being cancelled or redirected |
| `REVIEW` | A consequential or uncertain action needs explicit user review |
| `ERROR` | Realtime guarantees cannot currently be maintained |

Transitions are driven by versioned evidence and policy, not a single VAD threshold.

Examples:

~~~text
SPEAK + brief acknowledgement       -> SPEAK
SPEAK + substantive user correction -> INTERRUPTED -> LISTEN
LISTEN + short hesitation            -> WAIT -> LISTEN
LISTEN + stable completed request     -> THINK
THINK + quick local response ready    -> SPEAK
THINK + slow tool pending             -> optional acknowledgement -> WAIT/LISTEN
SPEAK + high residual echo only       -> SPEAK
~~~

## 10. Speculative and authoritative views

Continuous interaction needs two related views.

### Speculative view

- partial words may change;
- speaker attribution may change;
- floor state may change;
- provisional messages may merge or split;
- intended interruption may remain unresolved.

This view powers the live UI.

### Authoritative view

- uses committed ShrutiTranscript segments;
- records finalized speaker/floor attribution where available;
- preserves human corrections as separate history events;
- records exact tool/action requests and results;
- is append-oriented and suitable for exports and audit.

The speculative view must never overwrite authoritative history.

## 11. Asynchronous delegation

The voice loop and reasoning loop are separate.

~~~text
Bolio live session
  -> bounded delegation request
  -> application server or local delegation service
  -> Kriti / aKriti / search / LibreOffice
  -> partial guidance or final result
  -> Bolio floor manager
~~~

A delegation request includes:

~~~json
{
  "request_id": "delegate_...",
  "session_id": "duplex_...",
  "transcript_refs": ["seg_0012"],
  "context_snapshot_ref": "context_...",
  "capability": "document_query | propose_edit | search | calculate",
  "deadline_ms": 0,
  "cancellable": true,
  "requires_confirmation": true
}
~~~

Delegation policy:

- Prefill or warm reusable reasoning state where local resources permit.
- Return a bounded acknowledgement only when it improves interaction.
- Cancel obsolete work when the user changes or retracts the request.
- Never let a stale tool result silently override a newer request.
- Keep document edits as proposed patches until application confirmation.
- Record model, tool, schema, policy, and adapter versions.

## 12. Context management

Long sessions cannot retain unlimited raw model context.

Use layered state:

1. Recent realtime acoustic/token cache.
2. Recent authoritative transcript window.
3. Structured conversation state and unresolved requests.
4. Older timestamped transcript index.
5. Derived summaries that always reference authoritative source ranges.

Compaction runs off the realtime path. Before switching state, the replacement context must be prepared and validated. The current live path remains active until the replacement is ready.

## 13. Transport

### Same-device local mode

Use native audio callbacks, bounded ring buffers, and local authenticated IPC. WebRTC is unnecessary.

### Cross-device or remote runtime mode

Use a low-latency media protocol with:

- encrypted audio transport;
- packet-loss recovery or concealment;
- clock-drift handling;
- reconnect and session-resume behavior;
- a separate reliable channel for transcript, state, and tool events;
- regional or local-network routing where applicable.

Standard WebRTC is the first candidate for remote media. Reduced-roundtrip handshake proposals are research/watch items until implementation support and interoperability are mature. Transport optimization does not replace local model/runtime optimization.

## 14. Device targets

### RTX 2060 6 GB development machine

Realistic:

- Shruti Zero/Tiny streaming ASR;
- a small acoustic turn predictor;
- a small semantic state classifier;
- echo-cancellation and floor-manager experiments;
- interruptible audio playback;
- quantized small reasoning and synthesis experiments;
- adapter training for compact modules;
- duplex benchmark orchestration.

Not realistic:

- training a production-quality 7B native duplex model;
- running several 7B audio models concurrently;
- end-to-end training of a neural codec, duplex model, ASR, and synthesis stack;
- reproducing a frontier hosted voice service.

### Mobile and CPU targets

The D1/D2 system should degrade by capability negotiation:

~~~text
headset mode -> reduced echo-cancellation burden
speaker mode -> full echo cancellation and stricter floor confidence
low compute  -> acoustic rules + compact turn predictor
high compute -> acoustic + semantic ensemble
no synthesis -> streaming dictation remains available
~~~

## 15. Data requirements

Native duplex training needs synchronized separated channels containing:

- ordinary turn transitions;
- hesitation and long within-turn pauses;
- listener backchannels;
- cooperative overlap;
- intentional interruption;
- rejected or ignored interruption;
- correction and dissatisfaction;
- third-party/background speech;
- speech directed away from the assistant;
- topic switching;
- code-switching;
- noisy rooms and speaker echo.

Public data can support research, but Shruti needs owned, consented Hindi-English and later Indic duplex fixtures. Synthetic dialogue may bootstrap controlled events but cannot replace real timing, prosody, overlap, and room acoustics.

## 16. Chronological implementation plan

### Phase FD0: Contracts and replay harness

- Define `ShrutiDuplexSession` and event schemas.
- Implement deterministic timestamped audio/session replay.
- Add fixture ASR, synthesis, turn, and delegation adapters.
- Build a timeline viewer for microphone, render reference, transcript, states, and actions.

Exit: the entire state machine can be reproduced from one recorded fixture without live models.

### Phase FD1: Full-duplex audio I/O

- Capture microphone and render-reference streams.
- Add bounded queues, drift measurements, route changes, and interruption-safe playback.
- Implement baseline echo cancellation and expose quality metrics.

Exit: the system can play audio and capture intelligible user speech simultaneously on one declared device route.

### Phase FD2: Barge-in cascade

- Connect Shruti Tiny streaming ASR.
- Add acoustic activity detection and deterministic end-of-turn rules.
- Add interruptible streaming synthesis through an owned runtime boundary.
- Cancel playback while preserving microphone/transcript state.

Exit: intentional interruption stops output within the declared latency budget without corrupting the next transcript.

### Phase FD3: Learned floor prediction

- Train/evaluate future voice-activity projection.
- Train/evaluate semantic completion and interruption classification.
- Fuse acoustic, transcript, echo, and context evidence.
- Calibrate `respond`, `wait`, `continue`, `backchannel`, `interrupt`, and `abstain` outcomes.

Exit: the system improves interruption and pause handling over deterministic rules on held-out fixtures.

### Phase FD4: Asynchronous Kriti/tool delegation

- Add cancellable delegation requests and result guidance.
- Keep media responsive during document processing and tool calls.
- Add previewed LibreOffice actions with transcript and document references.

Exit: a slow document/tool operation does not delay capture, playback cancellation, or floor-state updates.

### Phase FD5: Long-session and cross-device operation

- Add context compaction, state replacement, reconnect, and session resume.
- Add WebRTC only for remote/cross-device media.
- Profile concurrent sessions, CPU-side queues, memory, and thermal behavior.

Exit: supported long sessions recover from route changes, reconnects, and context compaction without losing authoritative history.

### Phase FD6: Native duplex research

- Compare license-compatible open-weight checkpoints only as internal research controls.
- Prototype dual-stream codec/audio modeling.
- Build consented Indic duplex training/evaluation fixtures.
- Evaluate distillation or adapter paths toward a future Shruti Duplex Small.

Exit: promotion requires a measured advantage over FD3/FD4 under an explicit device and quality budget.

## 17. Success criteria

The first meaningful Bolio duplex release should:

- listen continuously while output audio is active;
- cancel output rapidly for intentional user interruption;
- avoid cancellation for declared backchannel and echo fixtures;
- maintain partial and committed transcript integrity;
- keep tool work off the realtime path;
- preserve responsive capture while a tool is slow;
- provide local operation on one declared desktop configuration;
- expose uncertainty instead of forcing a turn decision;
- complete one grounded, previewed, reversible LibreOffice workflow.

Native full-duplex model training is not required for this release.

