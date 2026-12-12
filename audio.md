# Arya audio

Clients may adapt microphone gain while idle; the server normalizes its own
processing copies for speech detection, endpointing, transcription, and barge-in.

## What the device sends

Send captured mono audio at input_rate, as PCM16 or Opus according to
[the client transport](client.md#2-the-start-frame-send-first).

- Client AGC may adapt while idle. Hold gain constant from capture or turn start
  through processing, reply playback, pauses, drain, and the final echo, including
  after interruption. Exclude speaker output and its echo from AGC learning.
- Do not add fixed digital gain, compression, limiting, gating, or noise
  suppression that lowers speech.
- Echo cancellation, beamforming, level-preserving format conversion, and
  analog preamp settings are allowed.
- A wake engine needing a different level adjusts only its own copy.
- Opus keeps DTX off and sends every packet while streaming, including silence.

[Client streaming rules](client.md#microphone-streaming-and-barge-in) define
when audio is sent, buffered, and muted.

[Server processing and acceptance criteria](https://github.com/Keryxion/hermes-converse/blob/main/specs/audio.md#what-the-server-does-with-it)
