---
title: "Capability: Events"
type: docs
weight: 30
prev: /docs/public-api/local-websocket/messages
next: /docs/public-api/local-websocket/capabilities-state
description: Event messages emitted by the local WebSocket.
summary: Details for the events capability and the ttsAmplitude event payload.
---

The `events` capability means the local WebSocket can push event notifications to integration clients.

## Event envelope
Events are sent with a generic envelope:

```json
{
  "type": "event",
  "payload": {
    "name": "ttsAmplitude",
    "data": {}
  }
}
```

Fields:
- `payload.name`: event name string
- `payload.data`: event-specific payload

## Event: ttsAmplitude
This legacy event reports audio levels on the local computer. For new speaking indicators, use the [Avatar Protocol](/docs/public-api/local-websocket/avatar-protocol/#speaking-portrait) to track the start, pause, resume, and end of each utterance. A quiet sample alone cannot tell you when playback ends.

```json
{
  "type": "event",
  "payload": {
    "name": "ttsAmplitude",
    "data": {
      "soundAmplitudeValue": 0.3,
      "animationId": "abc123"
    }
  }
}
```

Payload fields:
- `soundAmplitudeValue`: number in the range `0..1`
- `animationId`: identifier for the current animation (string, number, or `null`)

Notes:
- The event is only delivered to clients that completed the `hello` handshake with `clientType: "integration"`.
- Expect frequent updates while speech is active; debounce or smooth on your side if needed.
