# ada-viber-demo

A four-page front-end prototype for a **Rakuten Viber** demo of Ada's AI agent, wired to the live
Ada bot **`viber-ai-agent-demo`**. Modelled on `ada-banking-demo`, re-skinned to Viber (purple
`#7360F2`, authentic chat UI) and themed around **Viber Pay**, **Viber Out**, and the
**Viber-vs-WhatsApp** knowledge base.

| Page | File | What it is |
|------|------|-----------|
| **Web** | [`index.html`](index.html) | A Viber **Help Center** (search + topic tiles + popular articles) whose main job is to serve the **live Ada chat widget** via the Frontend Chat API (`embed2.js`, standard launcher). |
| **Channels** | [`channels.html`](channels.html) | Omni-channel showcase — **Web form, Email, SMS, WhatsApp, Messenger, X, Instagram, Voice**, plus a native **Viber** channel — each with a Viber-scenario mock conversation (Viber Pay pending transfer, Viber Out top-up, activation, frozen-wallet voice handoff…). |
| **App** | [`app.html`](app.html) | A Viber-native **mobile app** (Chats list, Viber Pay strip, Calls/Chats/Explore/**Support** tab bar). The **Support** tab opens a **custom Viber-skinned chat that is genuinely live** — driven by the real agent through Ada's **headless Frontend Chat API** (our own bubbles, `adaEmbed.sendMessage()` + `ada:message:received`). No backend, no API key. |
| **Custom UI** | [`custom.html`](custom.html) | Four in-app chat **design styles** over one agent — native Viber, dark premium, minimal, and a Rakuten-brand re-skin — to show Ada's look-and-feel flexibility. |

The bottom-left **view switcher** links all four pages.

## How the Ada agent is wired

**Web (`index.html`) — standard widget:**
```html
<script id="__ada" data-handle="viber-ai-agent-demo" data-lazy
        src="https://static.ada.support/embed2.js"></script>
```
`adaEmbed.start({handle, lazy:true, metaFields})` then `adaEmbed.toggle()` from any element.

**App (`app.html`) — headless (custom UI, still live):**
```js
window.adaSettings = { handle:"viber-ai-agent-demo", headless:true, enableProgrammaticControl:true };
// load embed2.js, then:
adaEmbed.subscribeEvent("ada:message:received", p => renderOurBubble(p.message));
adaEmbed.sendMessage(text);   // our Viber-skinned UI draws every message
```

## ⚠️ Prerequisite for the live App chat
The headless chat only initialises if the bot's **allowed websites** include this site's origin
(`https://richardkirk-ai.github.io`) — or the bot has **"all websites"** enabled. Set this in the
Ada dashboard: *viber-ai-agent-demo → Settings → Chat / allowed websites*.

## Hosting
Static site on **GitHub Pages** (`richardkirk-ai/ada-viber-demo`). No Cloudflare Worker is required —
the live chat runs entirely in the browser via the headless Frontend Chat API.

*Demo asset — not affiliated with or endorsed by Rakuten Viber.*
