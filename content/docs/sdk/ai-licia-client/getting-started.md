---
title: Getting started
type: docs
weight: 10
prev: /docs/sdk/ai-licia-client
next: /docs/sdk/ai-licia-client/rest
description: Install and initialize the ai_licia-client npm package.
summary: Install ai_licia-client and choose the Desktop WebSocket or REST client.
---

## Install

```bash
npm install ai_licia-client
```

## Choose a client

For a portrait or avatar, use `LocalWebSocketClient` in version 1.7.0 or later. Follow the [TypeScript portrait example](/docs/public-api/local-websocket/avatar-protocol/#typed-contract) and approve `avatar.events.read` in Desktop. You can skip the REST credentials below.

For REST and EventSub, use `AiliciaClient`. Keep your API key in a trusted environment and out of browser bundles.

## Configure REST

Set environment variables (recommended):

```bash
AI_LICIA_API_URL=https://api.getailicia.com/v1
AI_LICIA_API_KEY=your-api-key
AI_LICIA_CHANNEL=your-channel-name
```

If you keep a `.env` file in your project root, the client will try to load it automatically.

## Initialize

```ts {filename="init.ts"}
import { AiliciaClient } from 'ai_licia-client';

const client = new AiliciaClient(
  process.env.AI_LICIA_API_KEY,      // optional, uses env if absent
  process.env.AI_LICIA_CHANNEL,      // optional, uses env if absent
  process.env.AI_LICIA_API_URL       // optional, defaults to https://api.getailicia.com/v1
);
```

## Next steps

- Send REST events with `sendEvent` and `triggerGeneration`.
- Subscribe to EventSub with `streamEventSub`.
