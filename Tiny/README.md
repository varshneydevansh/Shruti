# Shruti Tiny

Shruti Tiny is the first device-oriented recognizer. It turns Zero’s offline learning pipeline into bounded-memory streaming dictation.

## Outcome

~~~text
live microphone chunks
  -> VAD
  -> cached streaming encoder
  -> provisional text
  -> stable committed segments
  -> local ShrutiTranscript
~~~

## Core concepts

Streaming audio, chunking, bounded context, state caches, Conformer/streaming encoders, VAD, partial-hypothesis stability, quantization, ONNX, CPU vectorization, profiler-driven optimization, and mobile runtime constraints.

