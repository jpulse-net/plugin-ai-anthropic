# jPulse Framework / Plugins / Anthropic AI Provider Plugin v1.0.4

Claude provider for `ai-core`. Streams Messages API completions into the turn loop, accounts for input / output / cache tokens in $/MTok, and stores the API key as a password field that Verify never returns to the browser.

Requires jPulse Framework >= 2.0.2. Installing this package pulls `ai-core` (`@jpulse-net/plugin-ai-core`).

`autoEnable` is true (the site chose to install it). Single-plugin package — not a bundle.

## Install

```bash
npx jpulse plugin install @jpulse-net/plugin-ai-anthropic
```

That command installs this plugin and, if needed, the `ai-core` bundle. Then:

1. Enable **ai-anthropic** under **Admin → Plugins** if it is not already enabled, and restart.
2. Open **Plugins → ai-anthropic → Configure**.
3. Paste the API key on the **Provider** tab.
4. Click **Verify API key** — it uses the value in the field, so you do not need to Save first. Then **Save Changes**.
5. On **Site Configuration → AI**, set the default provider / model (or the allowed list) to Anthropic.

Until the chat panel ships, start a thread and a turn over HTTP the same way `ai-mock` does. Guide: `/jpulse-docs/installed-plugins/ai-anthropic/README` — a trailing slash 404s.

## Hooks used

`onAiProviderRegister` and `onAiComplete`, defined by `ai-core`. This plugin only handles them. It does not import from `plugins/ai-core/`.

## Tests

Unit tests live in `webapp/tests/unit/` and use the framework Jest config (Babel, global setup, `.jpulse/app.json`). This tree has to sit at `plugins/ai-anthropic` inside a jPulse checkout.

From **this directory**:

```bash
npm test
```

Or the same `npx jest plugins/ai-anthropic/webapp/tests/unit --runInBand` from here or from the **framework repo root**. A bare `npx jest` against these files without that config treats them as CommonJS and fails on `import`.

## Plugin releases

- **1.0.4**, W-290, 2026-12-14: License rewritten as canonical BUSL 1.1: the plugin ships its own LICENSE file with the verbatim MariaDB Business Source License 1.1 text, a per-plugin Licensed Work parameter, Change Date 2030-01-01 converting to AGPL v3.0 (per version, with the canonical 4-year backstop), and the usage-reporting addendum as additional terms. `package.json` carries SPDX `BUSL-1.1`; `@license` source headers updated. No product change.
- **1.0.3**, 2026-10-01: Plugin icon is the Claude star (twelve round strokes, width 1.5) in place of the lettermark.
- **1.0.1**, W-236, 2026-09-19: Transient network failures (`ECONNRESET`, `ECONNREFUSED`, `ETIMEDOUT`, `EPIPE`, `EAI_AGAIN`, `UND_ERR_SOCKET`, `UND_ERR_CONNECT_TIMEOUT`) emit `retryable: true` so the turn loop retries. The cause code rides the message (`fetch failed (ECONNRESET)`). `ENOTFOUND` and TLS / certificate failures stay fatal.
- **1.0.0**, W-224, 2026-09-17: First release: published `ai-core` 1.0.0 contract (array `tool_use`, four-way usage, $/MTok price table), password key, unsaved Verify, Pricing tab override.
