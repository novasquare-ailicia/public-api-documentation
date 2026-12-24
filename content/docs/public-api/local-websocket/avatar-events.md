---
title: Avatar Event Reference
type: docs
weight: 70
prev: /docs/public-api/local-websocket/avatar-protocol
next: /docs/public-api/local-websocket/avatar-audio
description: Desktop speech events, Avatar Reactions, amplitude, and playback recovery for custom renderers.
summary: Match events by utterance and presentation ID to keep a speaking portrait or animated model in sync.
---

[Subscribe to the profiles you need](/docs/public-api/local-websocket/avatar-protocol/#subscribe-and-negotiate). Read the event name from `payload.name` and the fields from `payload.data`. The examples below use shortened, opaque IDs.

## Speech lifecycle

Use `avatar.speech.lifecycle.v1` for a speaking indicator. Desktop reports local playback, which can start later than [TTS generation](/docs/public-api/eventsub/events/#aittsgenerated).

```json
{
  "type": "event",
  "payload": {
    "name": "avatar.speech.started",
    "data": {
      "schemaVersion": 1,
      "avatarSessionId": "avs_...",
      "subscriptionId": "asub_...",
      "deliverySequence": 3,
      "emittedAtMs": 1789992000000,
      "utteranceId": "utt_1",
      "playbackOffsetMs": 0
    }
  }
}
```

| Event | Additional fields | How to update a speaking indicator |
| --- | --- | --- |
| `avatar.speech.prepared` | `utteranceId`, `sourceMessageId`, `audioItemId`, `activeSpeechDriver`, `availableProfiles`, optional `durationMs` and `characterId` | Leave the indicator unchanged. The item may still be queued. |
| `avatar.speech.started` | `utteranceId`, `playbackOffsetMs` | Track this utterance and turn the indicator on. |
| `avatar.speech.paused` | `utteranceId`, `playbackOffsetMs`, `reason` | Turn it off for the matching utterance and keep its ID. |
| `avatar.speech.resumed` | `utteranceId`, `playbackOffsetMs` | Turn it back on and resume timing from this offset. |
| `avatar.speech.ended` | `utteranceId`, `playbackOffsetMs`, `reason` | Turn it off and clear the ID only if it matches the tracked utterance. |

Pause reasons are `speaker_interruption`, `user_pause`, and `system_pause`. End reasons are `completed`, `discarded`, `interrupted`, `playback_error`, `account_changed`, and `shutdown`.

A queued item can end with `discarded` before it starts. Ignore that end event if a different utterance is playing. Clear the indicator on disconnect and restore it from the [snapshot](#state-snapshots) after subscribing again.

## Avatar Reactions

The optional [`avatar.emotion.v1` profile](/docs/public-api/local-websocket/avatar-protocol/#optional-reactions) carries the emotion selected for a spoken reply. For example, a portrait can switch to a smiling image for `HAPPY` while the speech events independently control its glow.

### When to expect a reaction

- A supported avatar output (Melt, VRM, or Live2D) must report that it is visible and supports the reaction for the active character. The model and reaction mappings must be current.
- A WebSocket subscription alone does not register a custom portrait as a visible avatar output. A standalone portrait can still follow speech and amplitude.
- Even with a visible avatar, some replies have no reaction. When the emotion is missing or `NONE`, Desktop skips both emotion events. Keep the default image in that case.

The `avatarEmotion` field can contain `HAPPY`, `EXCITED`, `SAD`, `ANGRY`, `SURPRISED`, `CURIOUS`, `PLAYFUL`, `EMBARRASSED`, and `CALM`. Each avatar may support a subset.

### Start

When you subscribe to both speech and emotion, `avatar.emotion.started` follows `avatar.speech.started` for the same `utteranceId`.

```json
{
  "type": "event",
  "payload": {
    "name": "avatar.emotion.started",
    "data": {
      "schemaVersion": 1,
      "avatarSessionId": "avs_...",
      "subscriptionId": "asub_...",
      "deliverySequence": 4,
      "emittedAtMs": 1789992000001,
      "presentationId": "presentation_1",
      "utteranceId": "utt_1",
      "sourceMessageId": "msg_1",
      "characterId": "character_1",
      "avatarEmotion": "HAPPY",
      "modelRevision": 2,
      "mappingRevision": 3
    }
  }
}
```

Store `presentationId` for the matching end event. Use `characterId` to route the cue to the correct character. If you use the character’s configured animations, check `modelRevision` and `mappingRevision` against your loaded configuration before applying them. Ignore stale or unmapped cues. Your renderer supplies the image or animation.

### End

`avatar.emotion.ended` follows `avatar.speech.ended` when both profiles are active. Match it by `presentationId` because it omits `utteranceId`. The `reason` uses the same values as the speech end event.

```json
{
  "type": "event",
  "payload": {
    "name": "avatar.emotion.ended",
    "data": {
      "schemaVersion": 1,
      "avatarSessionId": "avs_...",
      "subscriptionId": "asub_...",
      "deliverySequence": 8,
      "emittedAtMs": 1789992002500,
      "presentationId": "presentation_1",
      "reason": "completed"
    }
  }
}
```

Clear only the matching reaction. A resume keeps the same presentation and sends no extra emotion start, even if the playback offset returns to zero. Starting the utterance again after it ends creates a new presentation ID. On disconnect or a delivery gap, clear any stale reaction. Snapshots cannot recover missed emotion cues.

## Mouth layer

### Amplitude

The `avatar.mouth.amplitude.v1` profile supplies samples like this one.

```json
{
  "type": "event",
  "payload": {
    "name": "avatar.mouth.amplitude",
    "data": {
      "schemaVersion": 1,
      "avatarSessionId": "avs_...",
      "subscriptionId": "asub_...",
      "deliverySequence": 5,
      "emittedAtMs": 1789992000160,
      "utteranceId": "utt_1",
      "offsetMs": 160,
      "value": 0.64
    }
  }
}
```

Use `value` in the range `0..1` to adjust mouth opening or brightness for the playing `utteranceId`. `offsetMs` measures milliseconds from the start of that utterance. A zero sample can occur during speech. Keep the indicator on until a matching pause or end.

### Visemes and ARKit speech

The v1 contract defines `avatar.mouth.visemes` and `avatar.mouth.arkit_frames` as revisioned, chunked timelines. They are optional profiles and are not currently produced by Desktop.

A renderer may request several mouth profiles for negotiation, but applies only the utterance's `activeSpeechDriver`. Mouth profiles never control blinking, gaze, eyebrows, semantic expression, or body pose.

## Semantic expression layer

This example illustrates the baseline `avatar.expression.vrm.v1` schema. Desktop 1.14.0 accepts this profile but does not derive `avatar.expression.state` from speech. For live reactions, use [Avatar Reactions](#avatar-reactions).

```json
{
  "type": "event",
  "payload": {
    "name": "avatar.expression.state",
    "data": {
      "schemaVersion": 1,
      "avatarSessionId": "avs_...",
      "subscriptionId": "asub_...",
      "deliverySequence": 9,
      "emittedAtMs": 1789992000130,
      "revision": 12,
      "source": {
        "kind": "speech_delivery",
        "deliveryId": "angry",
        "utteranceId": "utt_...",
        "sourceMessageId": "msg_...",
        "audioItemId": "audio_...",
        "segmentIndex": 0,
        "mappingVersion": "speech-plan.v1"
      },
      "transitionMs": 120,
      "values": [
        {"expression": "angry", "weight": 0.9}
      ]
    }
  }
}
```

Standard expressions are `neutral`, `happy`, `angry`, `sad`, `relaxed`, and `surprised`. Weights are normalized to `0..1`, expression identifiers cannot repeat, and a newer `revision` replaces the previous state.

Blend the semantic expression beside the active mouth layer. Renderer-local blink and gaze remain separate.

## Semantic action layer

This example illustrates the baseline `avatar.action.semantic.v1` schema. Desktop 1.14.0 accepts this profile but does not turn speech gestures into `avatar.action.triggered` events.

```json
{
  "type": "event",
  "payload": {
    "name": "avatar.action.triggered",
    "data": {
      "schemaVersion": 1,
      "avatarSessionId": "avs_...",
      "subscriptionId": "asub_...",
      "deliverySequence": 10,
      "emittedAtMs": 1789992000140,
      "actionInstanceId": "action_...",
      "actionId": "nod",
      "intensity": 0.8,
      "durationMs": 500,
      "source": {
        "kind": "speech_gesture",
        "gestureId": "nod",
        "utteranceId": "utt_...",
        "sourceMessageId": "msg_...",
        "audioItemId": "audio_...",
        "segmentIndex": 0,
        "mappingVersion": "speech-plan.v1"
      }
    }
  }
}
```

Standard action identifiers are `wave`, `nod`, `shake_head`, `celebrate`, `laugh`, and `surprised_recoil`. Namespaced actions such as `ai.licia/wink` may be ignored by adapters that do not implement them.

`actionInstanceId` deduplicates one trigger. Actions may temporarily override local pose or expression, but the adapter must restore current state afterward. Snapshots do not replay actions.

## State snapshots

Desktop sends `avatar.state.snapshot` after `avatar.subscribed` and in reply to [`avatar.get_state`](/docs/public-api/local-websocket/avatar-protocol/#recovery). Here a portrait subscribes while speech is already playing.

```json
{
  "type": "event",
  "payload": {
    "name": "avatar.state.snapshot",
    "data": {
      "schemaVersion": 1,
      "avatarSessionId": "avs_...",
      "subscriptionId": "asub_...",
      "deliverySequence": 1,
      "emittedAtMs": 1789992000600,
      "selectedProfiles": ["avatar.speech.lifecycle.v1", "avatar.mouth.amplitude.v1"],
      "activeUtterance": {
        "utteranceId": "utt_1",
        "state": "playing",
        "playbackOffsetMs": 600,
        "sourceMessageId": "msg_1",
        "audioItemId": "audio_1",
        "activeSpeechDriver": "avatar.mouth.amplitude.v1",
        "availableProfiles": ["avatar.mouth.amplitude.v1"]
      }
    }
  }
}
```

When `activeUtterance` is `null`, clear the indicator. For `paused`, keep the utterance ID and leave the indicator off. For `playing`, turn it on and use `playbackOffsetMs` to resume timing. The snapshot contains no active emotion or presentation ID.

The initial snapshot starts the subscription sequence at 1. A requested snapshot includes the matching `requestId` and continues the existing sequence, including any binary audio chunks already delivered.

## Layer precedence

1. Apply exactly one negotiated speech driver to the mouth.
2. Blend semantic expression on the expression layer.
3. Keep local blink and gaze independent.
4. Let a semantic action temporarily override only the local layers required by that action.
5. Restore the current protocol state after the action completes.

Renderer asset names, bone names, morph target names, robot commands, and animation montage identifiers stay inside the adapter.
