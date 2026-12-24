---
title: Getting Started
type: docs
weight: 10
prev: /docs/public-api/local-websocket
next: /docs/public-api/local-websocket/messages
description: Connect to the local WebSocket, request scoped consent, and restore durable integration access.
summary: Step-by-step handshake for REST, Vision, and avatar integrations using the dashboard WebSocket.
---

## 1) Connect
On the same computer, Desktop listens on `ws://127.0.0.1:51743` by default (configurable via `INTEGRATION_WS_PORT`).

For another device on the same network, the user must enable Avatar LAN access in Desktop. Discover `_ailicia-avatar._tcp.local` with mDNS and connect to the advertised host and port using `ws://`. LAN clients can request only `avatar.events.read`; REST and Vision messages are rejected.

## 2) Send `hello`
Identify your app and declare the client type:

```json
{
  "type": "hello",
  "payload": {
    "clientType": "integration",
    "clientId": "lumia",
    "displayName": "Lumia",
    "version": "1.0.0"
  }
}
```

## 3) Read the `welcome`
The server responds with supported capabilities. `integration.auth` is present when the user is signed in and at least one authorization surface is available.

```json
{
  "type": "welcome",
  "payload": {
    "capabilities": ["events", "state", "integration.auth", "avatar.protocol.v1"],
    "authorizedScopes": []
  }
}
```

## 4) Request access
For a portrait, avatar, or speech visualizer, request only `avatar.events.read`. Follow the [avatar authorization and subscription example](/docs/public-api/local-websocket/avatar-protocol/#connection-and-authorization) using your own `clientId`. If the `welcome` message already lists that scope in `payload.authorizedScopes`, skip the request and subscribe.

The following example requests `rest.full` for a REST integration.

```json
{
  "type": "request_access",
  "payload": {
    "clientId": "lumia",
    "displayName": "Lumia",
    "requestedScopes": ["rest.full"]
  }
}
```

The dashboard app will show a consent modal to the user. The `clientId` must match the earlier `hello`.

## 5) Handle the response
If `rest.full` is approved, you receive the channel API key:

```json
{
  "type": "access_granted",
  "payload": {
    "requestId": "req_01HZXN5A",
    "apiKey": "sk_live_xxxxx",
    "scopes": ["rest.full"],
    "channelName": "mychannel"
  }
}
```

For `avatar.events.read`, you receive an opaque reconnect credential instead of an API key. Store `payload.reconnectCredential` securely and include it in the `payload` of future `hello` messages. Check `payload.authorizedScopes` in the next `welcome` to confirm access.

If the user denies, you receive:

```json
{
  "type": "access_denied",
  "payload": {
    "requestId": "req_01HZXN5A",
    "reason": "user_denied"
  }
}
```

## 6) Use the granted capability
For an avatar grant, send [`avatar.subscribe`](/docs/public-api/local-websocket/avatar-protocol/#subscribe-and-negotiate) on this connection.

For REST access, include the API key in the authorization header of your [REST requests](/docs/public-api/rest/endpoints).

```shell
Authorization: Bearer <API_KEY>
```

To revoke REST access, regenerate the API key in dashboard settings. Avatar grants can be revoked individually from the Desktop Integrations page.
