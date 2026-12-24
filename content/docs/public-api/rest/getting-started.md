---
title: Getting Started
type: docs
weight: 50
prev: /docs/public-api/rest/endpoints
next: /docs/public-api/rest/events
description: Step-by-step guide for authenticating, sending your first context event, triggering generations, and managing chat presence via REST.
---

## Steps
1) Get your API key (see [Authentication](/docs/public-api/authentication)).  
2) Add the header: `Authorization: Bearer <API_KEY>`.  
3) Choose an action: send context (`/v1/events`), trigger a reaction (`/v1/events/generations`), list/activate characters, or have ai_licia join/leave your chat.

`GAME_EVENT` replaces the current game snapshot. `INTEGRATION_STATE` replaces one integration's entry by source ID. See [replacement and expiry rules](/docs/public-api/rest/events#post-v1-events).

## First request (ingest an event)

```bash
curl -X POST https://api.getailicia.com/v1/events \
  -H "Authorization: Bearer ${API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "eventType": "GAME_EVENT",
    "data": {
      "channelName": "mychannel",
      "content": "Player reached level 20 with 2 HP remaining."
    }
  }'
'
```

Expected responses: `200 OK` success; `401` auth failure; `422` length issues.

## Trigger a reaction (rate limited)

```bash
curl -X POST https://api.getailicia.com/v1/events/generations \
  -H "Authorization: Bearer ${API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "eventType": "GAME_EVENT",
    "data": {
      "channelName": "mychannel",
      "content": "Jellab just landed a triple kill with Yasuo.",
      "options": {
        "mode": "FAST",
        "tts": true,
        "ttl": 8
      }
    }
  }'
'
```

{{< callout context="warning" title="Limits" >}}
`STANDARD` allows 1 request every ~25 seconds per API key. `FAST` has an independent 1 request per second window. The content limit is 1,000 characters for `/events` and 300 characters for `/generations`. `FAST` changes model execution only and preserves the accepted content you send. Use `ttl` to discard a time-sensitive request if processing has not started before it becomes stale.
{{< /callout >}}

## Manage characters & chat presence

- List available personas: `GET /v1/characters`
- Activate one: `PUT /v1/characters/{characterId}/active`
- Read channel runtime status: `GET /v1/channels/status`
- Make ai_licia join chat: `POST /v1/streams/{channelName}` (`mode=LIVE|TEST`)
- Ask her to leave: `DELETE /v1/streams/{channelName}`

See the dedicated docs for payloads/responses: [Send Context & Trigger Reactions](/docs/public-api/rest/events), [Character Management](/docs/public-api/rest/characters), [Channel Runtime Status](/docs/public-api/rest/channels), and [Control Chat Presence](/docs/public-api/rest/streams).

Next: consume outputs via [EventSub](/docs/public-api/eventsub).
