---
title: Avatar Protocol v1
type: docs
weight: 60
prev: /docs/public-api/local-websocket/capabilities-integration-auth
next: /docs/public-api/local-websocket/avatar-events
description: Connect to ai_licia Desktop for speech timing, mouth amplitude, Avatar Reactions, and optional TTS audio.
summary: Build a speaking indicator, subscribe to reactions, and recover playback state over the local WebSocket.
---

Use `avatar.protocol.v1` to follow speech as ai_licia Desktop plays it. A simple portrait can light up with just the **speech lifecycle** profile. You can add brightness changes, reactions, or audio independently.

## Runtime support

Desktop 1.14.0 supports the following profiles. Check the subscription response on each connection, since installed versions can differ.

| Profile | What Desktop sends |
| --- | --- |
| `avatar.speech.lifecycle.v1` | Preparation, start, pause, resume, and end of speech |
| `avatar.mouth.amplitude.v1` | Playback-aligned values from 0 to 1 for mouth movement or glow intensity |
| `avatar.emotion.v1` | [Avatar Reactions](/docs/public-api/local-websocket/avatar-events/#avatar-reactions) when speech carries a selected emotion |
| `avatar.audio.pcm-s16le.v1` | Mono signed 16-bit little-endian PCM from streaming TTS |
| `avatar.audio.opus.v1` | Mono raw Opus packets encoded from streaming TTS |

Desktop accepts `avatar.expression.vrm.v1` and `avatar.action.semantic.v1` for compatibility. Normal speech playback in 1.14.0 does not generate expression or action events from speech tone or gestures. For Avatar Reactions, request `avatar.emotion.v1`.

The v1 schema also defines `avatar.mouth.viseme-15.v1` and `avatar.mouth.arkit-speech.v1`. Desktop 1.14.0 rejects both profiles.

## Connection and authorization

Open `ws://127.0.0.1:51743` on the computer running Desktop. If the user enables Avatar LAN access, a device on the same network can discover `_ailicia-avatar._tcp.local` and connect to its advertised host and port. LAN access is limited to avatar authorization and avatar messages.

The browser rendering your overlay needs a connection to Desktop. In a cloud renderer, `127.0.0.1` points to the cloud renderer itself. The WebSocket supplies events to your code. Your streaming software determines where the resulting portrait can appear.

Start with a [`hello` message](/docs/public-api/local-websocket/getting-started/) that identifies your integration. Choose a stable client ID and use it in both messages below. On reconnect, include the saved `payload.reconnectCredential` in `hello`.

```json
{
  "type": "hello",
  "payload": {
    "clientType": "integration",
    "clientId": "portrait-overlay",
    "displayName": "Portrait Overlay",
    "version": "1.0.0"
  }
}
```

Check that the `welcome` message lists `avatar.protocol.v1` in `payload.capabilities`. If `payload.authorizedScopes` includes `avatar.events.read`, [subscribe](#subscribe-and-negotiate) immediately. Otherwise, sign in to Desktop and request only `avatar.events.read`.

```json
{
  "type": "request_access",
  "payload": {
    "clientId": "portrait-overlay",
    "displayName": "Portrait Overlay",
    "requestedScopes": ["avatar.events.read"]
  }
}
```

Wait for [`access_granted`](/docs/public-api/local-websocket/capabilities-integration-auth/) and check `payload.scopes`. Store `payload.reconnectCredential` securely for the next connection. Avatar clients do not need a REST API key.

## Subscribe and negotiate

Send one `avatar.subscribe` with all the profiles you need. A successful subscription replaces the previous one on this socket. An unsupported required profile rejects the whole request. If at least one profile is accepted, unsupported optional profiles appear in `payload.rejectedProfiles`.

### Speaking portrait

This request works without an avatar model or audio capture. For a simple on/off glow, you can omit the optional amplitude profile.

```json
{
  "type": "avatar.subscribe",
  "payload": {
    "requestId": "portrait-1",
    "protocolVersion": 1,
    "profiles": [
      {"id": "avatar.speech.lifecycle.v1", "required": true},
      {"id": "avatar.mouth.amplitude.v1", "required": false}
    ]
  }
}
```

Read `payload.acceptedProfiles` in `avatar.subscribed`, then apply the first `avatar.state.snapshot`. Use [speech events](/docs/public-api/local-websocket/avatar-events/#speech-lifecycle) to turn the glow on when playback starts or resumes and off when that utterance pauses or ends. Use amplitude only to vary brightness. A quiet syllable can have zero amplitude while playback is still active.

### Optional reactions

To add [emotion events](/docs/public-api/local-websocket/avatar-events/#avatar-reactions) alongside the glow, send this JSON subscription **in place of** the previous example or use the [TypeScript client](#typed-contract).

```json
{
  "type": "avatar.subscribe",
  "payload": {
    "requestId": "portrait-2",
    "protocolVersion": 1,
    "profiles": [
      {"id": "avatar.speech.lifecycle.v1", "required": true},
      {"id": "avatar.mouth.amplitude.v1", "required": false},
      {"id": "avatar.emotion.v1", "required": false}
    ]
  }
}
```

An accepted profile means Desktop can deliver cues. Subscribing alone does not enable reaction generation for a custom portrait. Keep the speaking indicator working even if no cue arrives.

### Optional audio

Request audio only if your renderer needs the actual sound. This example prefers Opus over binary frames and allows PCM and JSON Base64 as alternatives.

```json
{
  "type": "avatar.subscribe",
  "payload": {
    "requestId": "sub-72c6f988",
    "protocolVersion": 1,
    "profiles": [
      {"id": "avatar.speech.lifecycle.v1", "required": true},
      {"id": "avatar.mouth.amplitude.v1", "required": true},
      {"id": "avatar.audio.opus.v1", "required": false},
      {"id": "avatar.audio.pcm-s16le.v1", "required": false}
    ],
    "speechDriverPreference": ["avatar.mouth.amplitude.v1"],
    "audioTransportPreference": ["binary-v1", "json-base64"],
    "audioFormatPreference": [
      {
        "profile": "avatar.audio.opus.v1",
        "sampleRateHz": 48000,
        "channels": 1,
        "frameDurationMs": 20,
        "bitrateBps": 24000
      },
      {
        "profile": "avatar.audio.pcm-s16le.v1",
        "sampleRateHz": 24000,
        "channels": 1
      }
    ]
  }
}
```

Preference arrays are ordered from most to least preferred. If you supply `speechDriverPreference`, list each requested mouth profile exactly once. Every audio format preference must refer to a requested audio profile.

Desktop replies with the selected profiles, transport, and format.

```json
{
  "type": "avatar.subscribed",
  "payload": {
    "requestId": "sub-72c6f988",
    "protocolVersion": 1,
    "avatarSessionId": "avs_...",
    "subscriptionId": "asub_...",
    "acceptedProfiles": [
      "avatar.speech.lifecycle.v1",
      "avatar.mouth.amplitude.v1",
      "avatar.audio.opus.v1",
      "avatar.audio.pcm-s16le.v1"
    ],
    "rejectedProfiles": [],
    "audioTransport": "binary-v1",
    "audioFormat": {
      "profile": "avatar.audio.opus.v1",
      "sampleRateHz": 48000,
      "channels": 1,
      "frameDurationMs": 20,
      "bitrateBps": 24000
    }
  }
}
```

For Opus, include an explicit Opus format in `audioFormatPreference`. Without a format preference, Desktop uses source PCM when available. Read the actual format from `avatar.audio.prepared` for each stream.

See [Avatar Audio](/docs/public-api/local-websocket/avatar-audio) for format and binary framing details.

## Ordering and identity

Every JSON avatar event includes these fields in `payload.data`.

```json
{
  "schemaVersion": 1,
  "avatarSessionId": "avs_...",
  "subscriptionId": "asub_...",
  "deliverySequence": 1,
  "emittedAtMs": 1789992000123
}
```

`deliverySequence` belongs to one subscription and is assigned after authorization and profile filtering. A gap means a delivered event was missed. With `binary-v1`, binary audio chunks consume sequence numbers too. A client that observes only JSON messages will therefore see expected gaps and must process binary frames as part of the same sequence.

`utteranceId` links speech, mouth, audio, and the start of a reaction. `audioItemId` identifies the TTS queue item. Match reaction start and end by `presentationId`. After playback ends, replaying the same utterance creates a fresh presentation ID. Clear transient state when the session or subscription changes.

## Timing

Speech and mouth events use audio-relative integer millisecond offsets. On `avatar.speech.started` or `avatar.speech.resumed`, record a local monotonic timestamp and advance from the supplied `playbackOffsetMs`. `emittedAtMs` is diagnostic wall-clock time, not the animation clock.

The v1 playback rate is `1.0`. Evaluate late samples at the current audio-relative position or discard them. Do not accelerate animation to catch up.

## Recovery

On disconnect, clear the glow and any active reaction. Reconnect, authorize, and subscribe again. Desktop sends a [snapshot](/docs/public-api/local-websocket/avatar-events/#state-snapshots) immediately after each successful subscription. If you detect a delivery gap on an open connection, request a fresh snapshot using the current subscription ID.

```json
{
  "type": "avatar.get_state",
  "payload": {
    "requestId": "state-1",
    "subscriptionId": "asub_...",
    "lastDeliverySequence": 42
  }
}
```

The snapshot uses the next delivery sequence. Resume timing from `activeUtterance.playbackOffsetMs` when its state is `playing`. Snapshots do not replay missed reactions or audio.

## Subscription errors

A failed subscription returns `avatar.subscription_error`. For example, requiring an unsupported mouth profile produces this response.

```json
{
  "type": "avatar.subscription_error",
  "payload": {
    "requestId": "sub-72c6f988",
    "code": "required_profile_unsupported",
    "message": "Required profile avatar.mouth.viseme-15.v1 is not supported.",
    "profileId": "avatar.mouth.viseme-15.v1"
  }
}
```

Codes are `not_authorized`, `invalid_request`, `unsupported_protocol_version`, `required_profile_unsupported`, and `internal_error`.

## Typed contract

Install [`ai_licia-client@1.7.0`](https://www.npmjs.com/package/ai_licia-client/v/1.7.0) for typed subscriptions, event handlers, and validators. You can also send the JSON messages above directly.

```sh
npm install ai_licia-client@1.7.0
```

This example runs in a browser on the computer running Desktop. Place the portrait anywhere on your page. Replace the image paths with your own artwork. The portrait glows while ai_licia speaks, even if [no reaction is available](/docs/public-api/local-websocket/avatar-events/#when-to-expect-a-reaction).

```html
<div id="portrait" role="img" aria-label="ai_licia"></div>
<style>
  #portrait {
    width: 160px;
    height: 160px;
    background: center / contain no-repeat url("./neutral.png");
  }
  #portrait.speaking { filter: drop-shadow(0 0 8px #64eaff); }
  #portrait[data-emotion="HAPPY"] { background-image: url("./happy.png"); }
</style>
```

Bundle the TypeScript as a browser module and load it after the portrait element. Approve the avatar request in Desktop when prompted.

```typescript
import { LocalWebSocketClient } from 'ai_licia-client'

const portrait = document.querySelector<HTMLElement>('#portrait')!
let active: string | undefined
let reaction: string | undefined

function showSpeech(id?: string, playing = !!id) {
  active = id
  portrait.classList.toggle('speaking', playing)
}
function clearReaction() {
  reaction = undefined
  delete portrait.dataset.emotion
}

const client = new LocalWebSocketClient({
  clientId: 'portrait-overlay',
  webSocketFactory(url) {
    const socket = new WebSocket(url)
    socket.addEventListener('close', () => {
      showSpeech()
      clearReaction()
    })
    return socket
  }
})
const welcome = await client.sendHello()
if (!welcome.authorizedScopes?.includes('avatar.events.read')) {
  await client.requestAccess({ scopes: ['avatar.events.read'] })
}

client.onEvent('avatar.state.snapshot', ({ activeUtterance: speech }) => {
  clearReaction()
  showSpeech(speech?.utteranceId, speech?.state === 'playing')
})
client.onEvent('avatar.speech.started', e => showSpeech(e.utteranceId))
client.onEvent('avatar.speech.paused', e => {
  if (active === e.utteranceId) showSpeech(active, false)
})
client.onEvent('avatar.speech.resumed', e => showSpeech(e.utteranceId))
client.onEvent('avatar.speech.ended', e => {
  if (active === e.utteranceId) showSpeech()
})
client.onEvent('avatar.emotion.started', e => {
  if (active !== e.utteranceId) return
  reaction = e.presentationId
  portrait.dataset.emotion = e.avatarEmotion
})
client.onEvent('avatar.emotion.ended', e => {
  if (reaction === e.presentationId) clearReaction()
})

await client.subscribeAvatar({
  requestId: 'portrait-1',
  protocolVersion: 1,
  profiles: [
    { id: 'avatar.speech.lifecycle.v1', required: true },
    { id: 'avatar.emotion.v1', required: false }
  ]
})
```

Await `requestAccess` to receive the avatar grant. It contains a reconnect credential and no REST API key. The SDK's `access_granted` and `onAny` listeners only receive grants with an API key. Save `client.getReconnectCredential()` securely and pass it as `reconnectCredential` when creating the next client. Keep the credential out of your bundle and overlay URL.

The package includes the schemas and fixtures in its `schema/` directory.

- [`avatar-protocol.v1.schema.json`](https://github.com/novasquare-ailicia/ai_licia-core/blob/main/packages/ai_licia-client/schema/avatar-protocol.v1.schema.json)
- [`avatar-integration-auth.v1.schema.json`](https://github.com/novasquare-ailicia/ai_licia-core/blob/main/packages/ai_licia-client/schema/avatar-integration-auth.v1.schema.json)
- [`avatar-protocol.v1.fixtures.json`](https://github.com/novasquare-ailicia/ai_licia-core/blob/main/packages/ai_licia-client/schema/avatar-protocol.v1.fixtures.json)

To test locally, run `npm run simulator:avatar` from the [ai_licia-core repository](https://github.com/novasquare-ailicia/ai_licia-core) and add `port: 51744` to the client options above. The simulator sends a four-second speaking example with a `HAPPY` reaction. It also supports optional amplitude, expression and action fixtures, and silent PCM over JSON. Use Desktop to check actual reaction selection, Opus, and binary delivery.

## Adapter boundary

Your renderer chooses which image, expression, or animation represents each emotion. Keep the local asset names in your adapter and use one mouth driver at a time.

The [`examples/stackchan-adapter`](https://github.com/novasquare-ailicia/ai_licia-core/tree/main/examples/stackchan-adapter) example consumes this same protocol for a physical avatar. Unreal, VRM, Live2D, and browser integrations should follow the same boundary.
