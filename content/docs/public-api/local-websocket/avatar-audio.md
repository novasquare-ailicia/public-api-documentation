---
title: Avatar Audio
type: docs
weight: 80
prev: /docs/public-api/local-websocket/avatar-events
next: /docs/public-api/rest
description: Negotiate PCM or Opus TTS audio using JSON Base64 or compact binary WebSocket frames.
summary: Select an audio format independently from its WebSocket transport and keep it aligned with avatar events.
---

Audio is an optional Avatar Protocol profile. It uses the same authorization, subscription, `utteranceId`, `audioItemId`, and `deliverySequence` as speech and animation events. Do not open a second socket.

Desktop 1.14.0 delivers these audio profiles for streaming TTS. A complete audio file played from the queue can produce [speech lifecycle events](/docs/public-api/local-websocket/avatar-events/#speech-lifecycle) without sending any audio chunks. For a [speaking portrait](/docs/public-api/local-websocket/avatar-protocol/#speaking-portrait), you can omit audio entirely.

## Formats

| Profile | Encoding | Sample rates | Channels | Additional settings |
| --- | --- | --- | --- | --- |
| `avatar.audio.pcm-s16le.v1` | Signed 16-bit little-endian PCM | 24000, 44100, 48000 Hz | 1 | None |
| `avatar.audio.opus.v1` | Raw Opus packets | 24000, 48000 Hz | 1 | 20, 40, or 60 ms frames; 6000 to 128000 bit/s |

Opus payloads are individual raw Opus packets. They are not Ogg or WebM files and contain no container headers.

## Transports

| Transport | Chunk representation | Use when |
| --- | --- | --- |
| `binary-v1` | Binary WebSocket message | Efficiency and low decoding overhead matter |
| `json-base64` | `avatar.audio.chunk` JSON event with `dataBase64` | Simplicity or text-only WebSocket tooling matters |

Format and transport are independent. For example, Opus may be carried in Base64 JSON and PCM may be carried in a binary frame.

If `audioTransportPreference` is omitted, Desktop defaults to `json-base64`. For Opus, include a matching entry in `audioFormatPreference`. An Opus-only subscription without a format preference can succeed without delivering audio. See the [negotiation example](/docs/public-api/local-websocket/avatar-protocol/#optional-audio) and read `payload.audioTransport` and `payload.audioFormat` in `avatar.subscribed`.

## Stream lifecycle

Both audio profiles use the same three event names:

1. `avatar.audio.prepared` declares the final stream format.
2. Zero or more chunks carry ordered encoded audio.
3. `avatar.audio.completed` declares the final counts. Playback may still be in progress. Use the matching speech pause or end event to turn off a speaking indicator.

### Prepared

The three JSON examples show one short PCM stream with two samples in a single chunk.

```json
{
  "type": "event",
  "payload": {
    "name": "avatar.audio.prepared",
    "data": {
      "schemaVersion": 1,
      "avatarSessionId": "avs_...",
      "subscriptionId": "asub_...",
      "deliverySequence": 3,
      "emittedAtMs": 1789992000100,
      "utteranceId": "utt_...",
      "audioItemId": "audio_...",
      "encoding": "PCM_S16_LE",
      "sampleRateHz": 24000,
      "channels": 1
    }
  }
}
```

Opus additionally carries `encoding: "OPUS"`, `frameDurationMs`, and `bitrateBps`.

### JSON Base64 chunks

With `json-base64`, each chunk is a normal avatar event:

```json
{
  "type": "event",
  "payload": {
    "name": "avatar.audio.chunk",
    "data": {
      "schemaVersion": 1,
      "avatarSessionId": "avs_...",
      "subscriptionId": "asub_...",
      "deliverySequence": 4,
      "emittedAtMs": 1789992000110,
      "utteranceId": "utt_...",
      "audioItemId": "audio_...",
      "chunkIndex": 0,
      "sampleOffset": 0,
      "dataBase64": "AAAAAA=="
    }
  }
}
```

For PCM, Base64 decodes directly to little-endian signed 16-bit samples. For Opus, it decodes to one raw Opus packet.

### Completed

```json
{
  "type": "event",
  "payload": {
    "name": "avatar.audio.completed",
    "data": {
      "schemaVersion": 1,
      "avatarSessionId": "avs_...",
      "subscriptionId": "asub_...",
      "deliverySequence": 5,
      "emittedAtMs": 1789992000120,
      "utteranceId": "utt_...",
      "audioItemId": "audio_...",
      "chunkCount": 1,
      "totalSamples": 2
    }
  }
}
```

`chunkIndex` starts at zero. `sampleOffset` and `totalSamples` count decoded mono samples at the negotiated sample rate, including Opus frame padding when present.

## binary-v1 frame

With `binary-v1`, prepared and completed remain JSON events. Each audio chunk becomes one binary WebSocket message with this big-endian header:

| Offset | Size | Field | Value |
| ---: | ---: | --- | --- |
| 0 | 4 | Magic | ASCII `AVP1` |
| 4 | 1 | Frame type | `1` for audio chunk |
| 5 | 1 | Frame version | `1` |
| 6 | 2 | Flags | `0` |
| 8 | 8 | Delivery sequence | Unsigned 64-bit integer |
| 16 | 4 | Chunk index | Unsigned 32-bit integer |
| 20 | 8 | Sample offset | Unsigned 64-bit integer |
| 28 | 2 | Audio item ID length | Unsigned 16-bit byte count |
| 30 | variable | Audio item ID | UTF-8 bytes |
| following | remaining | Audio payload | PCM bytes or one Opus packet |

The frame does not repeat `utteranceId` or the encoding. Resolve its `audioItemId` against the preceding `avatar.audio.prepared` event and the subscription's negotiated format.

Binary chunks consume the same contiguous `deliverySequence` as JSON avatar events. The JavaScript decoder rejects sequence numbers and sample offsets above `Number.MAX_SAFE_INTEGER`.

The [client source on GitHub](https://github.com/novasquare-ailicia/ai_licia-core/blob/e6713b152eda9152789277e8673697c1d8d67872/packages/ai_licia-client/src/avatarProtocol.ts) includes `decodeAvatarBinaryAudioFrame`. When building from that revision, you can handle decoded frames with `LocalWebSocketClient.onBinaryAudio`. The [published npm version 1.6.0](/docs/public-api/local-websocket/avatar-protocol/#typed-contract) lacks these helpers.

```typescript
client.onBinaryAudio((frame) => {
  audioQueue.push({
    audioItemId: frame.audioItemId,
    chunkIndex: frame.chunkIndex,
    sampleOffset: frame.sampleOffset,
    encodedBytes: frame.data
  });
});
```

## Playback guidance

- Buffer enough audio for the selected device before starting playback.
- Align animation to `avatar.speech.started`. The first chunk can arrive before playback starts.
- Keep audio and mouth events keyed by the same `utteranceId`.
- Preserve chunk order and detect delivery gaps before decoding.
- On reconnect, start a new subscription. Snapshots recover avatar state, not earlier audio chunks.
- Never play both Desktop audio and renderer audio unless the user explicitly wants duplicated output.
