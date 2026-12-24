---
title: API reference
type: docs
weight: 50
prev: /docs/sdk/ai-licia-client/legacy-chat-sse
next: /docs/public-api
description: Quick reference of methods, exports, and environment variables for ai_licia-client.
summary: Methods, streams, and env vars at a glance.
---

## Exports

- `AiliciaClient`
- `LocalWebSocketClient` for [Desktop avatar events](/docs/public-api/local-websocket/avatar-protocol/#typed-contract)
- `AvatarEmotion`, `AVATAR_EMOTIONS`, `validateAvatarProtocolMessage`, `validateAvatarProtocolSequence`, and `decodeAvatarBinaryAudioFrame`
- `GenerationMode`
- `GenerationOptions`
- Public types from `./interfaces` (EventSub types, payloads, stream options, and chat types)

## Desktop WebSocket methods

These methods are available on `LocalWebSocketClient` in 1.7.0. For a speaking portrait, request only `avatar.events.read` and subscribe to speech and optional reactions.

| Method | Purpose |
| --- | --- |
| `sendHello()` | Connect and check capabilities and authorized scopes. |
| `requestAccess({ scopes: ['avatar.events.read'] })` | Await Desktop approval for avatar events without requesting a REST key. |
| `getReconnectCredential()` | Read the credential to store securely for reconnection. |
| `onEvent(name, handler)` | Register a typed [event handler](/docs/public-api/local-websocket/avatar-events/) before subscribing. |
| `subscribeAvatar(options)` | Request profiles and check which ones Desktop accepted. |
| `requestAvatarState(options)` | Request a fresh snapshot for the current subscription. |
| `onBinaryAudio(handler)` | Receive decoded [binary audio frames](/docs/public-api/local-websocket/avatar-audio/) when negotiated. |
| `close()` | Disconnect and cancel pending requests. |

## Methods

The following methods belong to `AiliciaClient`.

| Method | Purpose |
| --- | --- |
| `sendEvent(content, ttl?)` | Replace the single game context. |
| `sendIntegrationState(sourceId, content, ttl?)` | Replace one source in the integration block (since 1.7.0). |
| `clearIntegrationState(sourceId)` | Remove only that integration source (since 1.7.0). |
| `triggerGeneration(content, options?)` | Trigger an immediate AI response, optionally selecting `STANDARD` or `FAST`, TTS delivery, and a generation TTL. |
| `listCharacters()` | List characters available to the authenticated streamer. |
| `setActiveCharacter(characterId)` | Set the active character for the streamer. |
| `requestStreamJoin(channelName?)` | Ask ai_licia to join a channel. |
| `requestStreamLeave(channelName?)` | Ask ai_licia to leave a channel. |
| `streamEventSub(options?)` | Subscribe to the unified EventSub SSE stream. |
| `streamPublicChatMessages(options)` | Legacy public chat SSE (deprecated). |
| `AiliciaClient.getInstance(config)` | Get or create a singleton instance. |

## Environment variables

| Name | Purpose |
| --- | --- |
| `AI_LICIA_API_URL` | Override API base URL (default: `https://api.getailicia.com/v1`). |
| `AI_LICIA_API_KEY` | API key for authentication. |
| `AI_LICIA_CHANNEL` | Default channel name for requests. |
