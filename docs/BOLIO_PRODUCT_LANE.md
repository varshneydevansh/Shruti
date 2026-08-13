# Bolio Product Lane

Bolio is a cross-device, local-first voice workspace powered by Shruti. It is an application family, not a browser extension. Desktop, mobile, web/browser, and LibreOffice are peer product surfaces over one Bolio application core.

The existing browser extension is useful implementation history and an integration client. It does not define Bolio's product scope or delivery order. See `BOLIO_CROSS_DEVICE_PLAN.md`.

## Product boundary

~~~text
Shruti
  model family + runtime + ShrutiTranscript

Bolio
  cross-device recording, dictation, transcription, notes, search,
  exports, optional encrypted sync, and application integrations
~~~

Bolio remains a separate product repository. It should not become the name of the speech model.

## Product thesis

Bolio is not only a dictation shell. Its durable advantage should come from combining an owned local speech runtime with a shared cross-device workspace and safe application actions.

~~~text
say something
  -> preserve what was heard and what remains uncertain
  -> turn committed speech into a note or explicit request
  -> ground the request in the active application or document
  -> preview any consequential change
  -> let the user approve, correct, undo, or reject it
~~~

Bolio should compete on measurable outcomes:

- reliable local transcription on declared device classes;
- strong Indic, English, and code-mixed speech handling;
- low correction burden rather than an unsupported universal accuracy claim;
- consistent sessions and notes across desktop, mobile, browser, and LibreOffice;
- structured Writer, Calc, and Impress operations instead of blind text pasting;
- traceable corrections that improve Shruti through an offline, versioned training process;
- privacy that does not require a cloud account for core use.

The first proof of differentiation is not a complete meeting platform. It is dependable local dictation plus one previewable structured LibreOffice workflow using the same contracts that later clients will consume.

## Existing implementation migration

The historical browser client uses the Web Speech API. Migrate its useful behavior into the cross-device architecture without treating it as the foundation:

1. Define shared Bolio note, recording, session, export, and synchronization contracts.
2. Add a `SpeechRuntime` boundary that consumes versioned `ShrutiTranscript` events.
3. Build the desktop local proof and shared application core.
4. Reconnect browser dictation as one client through the same contracts.
5. Add native mobile and LibreOffice clients using platform-specific capture and lifecycle adapters.
6. Add meeting/lecture mode only after recording, consent, transcript review, and sustained-device profiling are robust.

## Product surfaces

- desktop, mobile, browser, and LibreOffice clients;
- live local dictation and recording;
- cross-device voice notebook;
- transcript review with uncertain words;
- local search;
- export to text, Markdown, PDF, Writer, and Calc;
- optional end-to-end encrypted synchronization;
- later meeting, lecture, interview, and appointment sessions.

## Ownership across projects

| Component | Owns | Must not own |
| --- | --- | --- |
| Shruti | acoustic recognition, streaming state, timestamps, language evidence, confidence, and speaker-label primitives | notes, document edits, or application UX |
| Bolio | recording sessions, notes, corrections, search, exports, shortcuts, integrations, and optional synchronization | hidden model-specific output parsing or silent document mutation |
| aKriti | source-grounded document state and extraction | speech recognition |
| Kriti | bounded reasoning and proposed application/document actions | unreviewed authority over user documents |
| LibreOffice bridge | document context, patch preview, native application, undo, and result reporting | speech/model inference policy |

Every boundary uses a versioned contract. A client may replace a runtime implementation without changing transcript meaning or bypassing review rules.

## Monetization boundary

The model/runtime and Bolio application may have different distribution choices. Potential paid value is application polish, cross-device workflow, premium local features, enterprise deployment, and support. Privacy must not be weakened to create a subscription.

## Why the name works

Bolio is short, memorable, and associated with speaking into text. It is the user-facing cross-device voice workspace while Shruti remains the technical model and runtime family.
