<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/outlet/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/brand/outlet/banner-light.png">
  <img alt="Outlet. Apps plug in. You bring the AI." src="docs/brand/outlet/banner-light.png" width="1280">
</picture>

<p align="center">
  <a href="#run-from-source">Get started</a> ·
  <a href="#add-it-to-an-app">Browser SDK</a> ·
  <a href="docs/protocol.md">Protocol</a> ·
  <a href="SECURITY.md">Security</a> ·
  <a href="CONTRIBUTING.md">Contributing</a>
</p>

# Outlet

**Apps plug in. You bring the AI.**

![A web app connects to Outlet, the user approves it, and a meal estimate runs on the user's ChatGPT plan](docs/evidence/outlet-demo.gif)

*Crumb, the reference app, running locally. Waiting on the model is sped up.*

Outlet lets a web app use the AI its users already have. The user runs a small desktop connector, approves your site, and your app sends inference requests through it. You ship the software; the model access stays with the user.

- **No inference bill.** Requests run on the user's own AI connection, so your costs do not grow with usage.
- **No keys to hold.** Credentials stay on the user's laptop. Your app gets a scoped, expiring session that the user can pause or revoke.
- **Your backend stays yours.** Tools, state and agent loops run on your server. Outlet does inference only: no shell, no MCP, no tool execution.
- **About ten lines to add.** A dependency-free browser SDK with TypeScript types: `connectAI()`, then `ai.generate()`.

> **Renaming in progress.** Outlet was called Bring AI. The desktop app, the `@bring-ai/browser` package and the commands below still use the old name until the code rename lands.

**Alpha:** existing Codex is verified on macOS. Direct ChatGPT sign-in is experimental. [Tested behavior and limitations](docs/validation.md).

## How it connects

```mermaid
sequenceDiagram
  participant Server as App server
  participant Web as App in browser
  participant Local as Bring AI on laptop
  participant AI as User's AI provider
  Server->>Web: Prompt, context and response schema
  Web->>Local: Request connection
  Note over Local: User approves the exact site, account and limits
  Web->>Local: Generate using origin-bound session
  Local->>AI: Inference only, using user's access
  AI-->>Local: Model output
  Local-->>Web: Validated response
  Web->>Server: Result or proposed app tool action
  Note over Server: Validate, authorize and run app tools here
```

![Outlet desktop window](docs/evidence/outlet-main.png)

## Try the desktop app

Local macOS Apple Silicon builds are in `dist/`. Open `dist/mac-arm64/Bring AI.app`. This is an **unsigned development build**, not a notarized public release. Bring AI can install the Codex or Claude client for you, without Node, npm or terminal steps. Existing installations and sign-ins are reused. Developers building the source need Node 22+.

1. Open Bring AI. Choose **Install** for a missing Codex or Claude client. Bring AI downloads the provider’s official native installer, installs the client for your user account, then starts browser sign-in. If it is already installed, choose **Sign in** or **Connect**. Progress, Cancel and an **Open browser** fallback appear in the same row. Failed setup offers the fixed official instructions.
2. In a participating app, choose **Connect my AI**. Allow the browser's local-network permission if requested.
3. Compare the six-digit code and exact site origin in Bring AI. Select the connection, duration and request allowance, then allow the app.
4. Use **Configure → Model** to pick a model from a dropdown. Codex choices come from its installed client catalog; Claude uses supported model aliases. New app connections use the selected model.
5. Closing the window keeps Bring AI running in the menu bar (system tray on other platforms). Its menu offers **Open Bring AI**, **History**, **Pause AI access**, **Revoke all web apps**, **Open at login**, and **Quit Bring AI**. Quit stops answering apps; approved app sessions are kept and resume when it starts again, until they expire or you revoke them. A pause also stays on until you resume. Login startup is optional and opens in the background.
6. **History** in the menu or window shows the last 100 requests: app origin, provider/model, time, duration and status. This metadata is encrypted locally, survives restarts and can be cleared. History starts with requests made after this feature was installed; prompt/response content remains outside the saved log.

The installers are documented by [OpenAI](https://learn.chatgpt.com/docs/codex/cli) and [Anthropic](https://code.claude.com/docs/en/setup), checked 2026-11-09. Complete clean-machine installation and first sign-in still need acceptance testing; existing local clients are not replaced to simulate that test.

**Verified route:** existing Codex on macOS, with real inference through the browser SDK. **Experimental route:** direct ChatGPT OAuth and Responses inference, implemented from the documented OSS/local flow and tested with synthetic OAuth/inference fixtures; a fresh live sign-in still needs user verification. This connector is not a promise of support for every subscription or third-party hosted app. The installed Claude adapter detects sign-in and enforces an inference-only configuration; this machine’s live request was rejected for insufficient credits, so successful Claude inference remains unverified. Local-model adapters are not implemented.

The model runs at the provider when using Codex or ChatGPT; the credentials and connection manager live on your laptop. This does not mean the model runs offline on the laptop.

## Run from source

The desktop renderer uses React 19, HeroUI v3 and HeroUI Pro. A developer building the desktop app needs a HeroUI Pro license and CLI sign-in; end users run the bundled app without those development tools. Pro source remains in ignored `node_modules`, separate from this project’s Apache-2.0 code.

```sh
npm ci --ignore-scripts
npx heroui-pro login
npx heroui-pro install react --yes --skip-peers
npm rebuild electron
npm start
```

`npm start` builds the static UI before launching Electron. The renderer runs from local files with no network access or Node integration. Backend-only checks can run with `npm ci --ignore-scripts && npm test`, without a HeroUI login. CI packages the desktop app only when the `HEROUI_AUTH_TOKEN` repository secret is configured.

Run examples in separate terminals, then open the printed URLs:

```sh
npm run demo                         # Daylight meal journal, port 4361
node scripts/demo-server.mjs --notes # Margin notes, port 4362
```

Bring AI uses `127.0.0.1:4360`. It never binds a LAN address. Example servers expose only their own public files and a context endpoint. They are reference consumers, not part of the connector's runtime. The previous Bite prototype is separate.

## Add it to an app

The SDK lives at `packages/browser/`; it has no runtime dependencies and includes TypeScript declarations. It is not published to npm yet. Install from this checkout or copy the module into your build.

```js
import { connectAI } from "@bring-ai/browser";

const ai = await connectAI({
  name: "My app",
  purpose: "Summarize the note you choose to submit.",
  requires: ["text"],
  onPairing({ verificationCode, approvalUrl }) {
    // Show the code and an "Open Bring AI" link in your app.
    // The user approves in the trusted desktop window.
  },
});

const result = await ai.generate({
  messages: [{ role: "user", content: "Summarize this note…" }],
});
console.log(result.output);
```

For typed JSON, request `structuredOutput` when connecting and pass an `outputSchema` to `generate`. Images use the `image` capability and `{ mime, data }` attachments with base64 bytes. `streaming` is an explicit capability: the Codex adapter returns a complete message; direct Responses supports deltas. `onText` is provisional until the completed receipt arrives.

Applications execute their own tool loops. A schema can describe `{action, arguments}`; the app server validates the result and applies its normal user authorization before doing anything. This version exposes no MCP, shell or tool execution operation.

Use `signal` to cancel, `ai.status(requestId)` to recover a retained result, and `ai.disconnect()` to revoke the app session. Inference is never automatically replayed after a dropped connection. See the [protocol](docs/protocol.md), [security model](SECURITY.md) and [validation record](docs/validation.md).

## Build and contribute

```sh
npm test
npm run build           # macOS DMG and ZIP
npm run build:windows   # Windows NSIS, build on Windows
npm run build:linux     # Linux AppImage, build on Linux
```

Electron bundles the desktop runtime. Provider credentials are encrypted using the OS credential service before an atomic owner-only file write. Linux refuses the plaintext `basic_text` storage backend. App grants are kept in the same encrypted file, with hashes of their tokens rather than the tokens, and are removed when they expire, are revoked, or their account is disconnected. Inference results are kept in memory only; retained results expire after two minutes, idle cleanup may add 15 seconds. Request allowances limit admitted calls, not exact token cost or provider quota. Failed admitted requests also consume the allowance.

The first release target is desktop Chrome/Chromium on macOS. Windows/Linux packaging configuration and CI are included but are unverified locally. Firefox, Safari, mobile, background jobs and a signed auto-updater are not claimed. An extension transport can be added if browser compatibility evidence warrants it; it is not required by this implementation.

Apache-2.0. See [CONTRIBUTING.md](CONTRIBUTING.md). Reusable logos, banners and the repository preview are in [docs/brand](docs/brand/README.md). Source is on GitHub at [rohan1chaudhari/outlet](https://github.com/rohan1chaudhari/outlet). No npm package, signed installer or download service has been published yet; build from source.

## Provider references

Accessed 2026-11-08: OpenAI [OSS/local sign-in](https://developers.openai.com/siwc/token-sharing-open-source/sign-in), [session handling](https://developers.openai.com/siwc/token-sharing-open-source/profiles-and-sessions), [Responses usage](https://developers.openai.com/siwc/token-sharing-open-source/models-and-inference), and [preview limits](https://developers.openai.com/siwc/token-sharing-open-source/preview-limitations). OpenAI's [overview](https://developers.openai.com/siwc/token-sharing-open-source) distinguishes eligible OSS/local use from paid/remotely hosted integrations; a neutral bridge does not establish permission for every downstream integration.

Browser behavior: [Chrome Local Network Access](https://developer.chrome.com/blog/local-network-access). Credential storage: [Electron safeStorage](https://www.electronjs.org/docs/latest/api/safe-storage).
