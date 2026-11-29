---
name: ziqx-connect-sdk
description: Integrate the @ziqx/connect Node.js SDK to send WhatsApp text, approved templates, or media with a Ziqx Connect API key. Use when implementing or debugging outbound messaging through Ziqx Connect.
---

# Ziqx Connect SDK

Install `@ziqx/connect` and instantiate `ZConnect` in server-side Node.js 18+ code. Use the `zqxwa_` key from **Settings → API & webhooks** for the connected WhatsApp account at `https://connect.ziqx.cc`. Read the key from a server-only secret, such as `ZIQX_CONNECT_API_KEY`.

```ts
import { ZConnect } from "@ziqx/connect";

const connect = new ZConnect(process.env.ZIQX_CONNECT_API_KEY!);

const send = await connect.sendTemplateMessage({
  to: "919876543210",
  template: { name: "order_ready", language: "en_US" },
});
```

| Use case | Method and fields |
| --- | --- |
| Free-form text | `sendMessage({ to, text })` |
| Approved template | `sendTemplateMessage({ to, template: { name, language, components? } })` |
| Media | `sendMediaMessage({ to, media: { type, link }, ... })` or use an existing Meta `mediaId` in place of `link`. |

Include the recipient's country code. Use free-form text or media within the WhatsApp customer service window. For business-initiated messages, use an approved template with its exact language code and components. Keep numbered parameters in ascending order within each component. For media, use a public URL or existing Meta media ID. Supported types are `image`, `video`, `audio`, `document`, and `sticker`.

Each method accepts an optional `accountId` in its payload to check the key's account and an optional second argument `{ signal }` for cancellation or a deadline. The default origin is `https://wapi.ziqx.net`. For a different deployment, pass `new ZConnect(key, { apiUrl })` with the origin alone.

On success, store `metaMessageId` to correlate delivery events. `messageId` and `contactId` can be null. The send result represents provider acceptance. Use delivery events for delivery confirmation.

Catch `ZConnectError` for API status and error details. Fetch and cancellation errors retain their native types. Use mocked fetch responses when testing. The SDK makes one request per send, and a timeout can occur after acceptance, so check the outcome before resending.
