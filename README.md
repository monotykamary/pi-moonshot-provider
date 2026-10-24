<div align="center">

# 🌙 pi-moonshot-provider

**Kimi K2.6, K2.5 & more via [Moonshot AI](https://www.moonshot.ai/)**

_Native Moonshot API with reasoning, vision, and cache support for [pi](https://github.com/earendil-works/pi-coding-agent)._

[![pi extension](https://img.shields.io/badge/pi-extension-blueviolet)](https://github.com/earendil-works/pi-coding-agent)
[![license](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)

</div>

## Pi 1.0 compatibility

Tested with Pi **1.0.0**. Host-provided packages remain wildcard peers; development uses exact SDK pins.
Run `bun run test:pi` for offline manifest, catalog, lifecycle and streaming checks. To test an installed host, set `PI1_HOST_PACKAGE` to its package directory; add `PI1_HOST_ENTRY=bundle` for its bundled CLI runtime. The probe stubs all network requests and never uses a live provider endpoint.

---

## Features

- **Kimi K2.6** — Latest flagship model with multimodal input, long-horizon coding, and agentic reasoning
- **Kimi K2.5** — Previous flagship with vision support and thinking mode
- **Kimi K2 Thinking** — Deep reasoning variants for complex problems
- **Kimi K2 Turbo** — High-speed variants (60-100 tok/s) for responsive applications
- **Moonshot V1** — Legacy text-only models (8K/32K/128K context)
- **Cost Tracking** — Per-model pricing for budget management
- **Reasoning Support** — Thinking mode via zai format
- **Vision Support** — Image input on K2.6 and K2.5
- **Quiet live model sync** — Models refresh from the Moonshot API in the background, at most hourly and by one pi process at a time ([details](#model-sync))

## Installation

### Option 1: Using `pi install` (Recommended)

Install directly from GitHub:

```bash
pi install https://github.com/monotykamary/pi-moonshot-provider
```

Then set your API key and run pi:
```bash
# Recommended: add to auth.json
# See Authentication section below

# Or set as environment variable
export MOONSHOT_API_KEY=your-api-key-here

pi
```

Get your API key at [platform.kimi.ai/console/api-keys](https://platform.kimi.ai/console/api-keys).

### Option 2: Manual Clone

1. Clone this repository:
   ```bash
   git clone https://github.com/monotykamary/pi-moonshot-provider.git
   cd pi-moonshot-provider
   ```

2. Set your Moonshot API key:
   ```bash
   # Recommended: add to auth.json
   # See Authentication section below

   # Or set as environment variable
   export MOONSHOT_API_KEY=your-api-key-here
   ```

3. Run pi with the extension:
   ```bash
   pi -e /path/to/pi-moonshot-provider
   ```

## Available Models

| Model | Context | Vision | Reasoning | Input $/M | Output $/M | Cache Read $/M |
|-------|---------|--------|-----------|-----------|------------|----------------|
| Kimi K2.6 | 262K | ✅ | ✅ | $0.95 | $4.00 | $0.16 |
| Kimi K2.7 Code | 262K | ✅ | ✅ | $0.95 | $4.00 | $0.19 |
| Kimi K2.7 Code HighSpeed | 262K | ✅ | ✅ | $1.90 | $8.00 | $0.38 |
| Kimi K3 | 1.0M | ✅ | ✅ | $3.00 | $15.00 | $0.30 |
| Kimi K3.1 Pro | 1.0M | ✅ | ✅ | — | — | — |
| Kimi K3.1 Pro Highspeed | 1.0M | ✅ | ✅ | — | — | — |

*Costs are per million tokens. Prices subject to change — check [platform.moonshot.ai](https://platform.moonshot.ai/docs/pricing/chat) for current pricing.*

## Usage

After loading the extension, use the `/model` command in pi to select your preferred model:

```
/model moonshot kimi-k2.6
```

Or start pi directly with a Moonshot model:

```bash
pi --provider moonshot --model kimi-k2.6
```

## Authentication

The Moonshot API key can be configured in multiple ways (resolved in this order):

1. **`auth.json`** (recommended) — Add to `~/.pi/agent/auth.json`:
   ```json
   { "moonshot": { "type": "api_key", "key": "your-api-key" } }
   ```
   The `key` field supports literal values, env var names, and shell commands (prefix with `!`). See [pi's auth file docs](https://github.com/badlogic/pi-mono) for details.
2. **Runtime override** — Use the `--api-key` CLI flag
3. **Environment variable** — Set `MOONSHOT_API_KEY`

Get your API key at [platform.kimi.ai/console/api-keys](https://platform.kimi.ai/console/api-keys).

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `MOONSHOT_API_KEY` | No | Your Moonshot AI API key (fallback if not in auth.json) |
| `PI_PROVIDER_SYNC_TTL_MS` | No | Model sync freshness window in ms (default `3600000`; `0` = revalidate every session start) |

## Configuration

Add to your pi configuration for automatic loading:

```json
{
  "extensions": [
    "/path/to/pi-moonshot-provider"
  ]
}
```

### Compat Settings

Moonshot's API requires specific compatibility settings:

- **`supportsDeveloperRole: false`** — All models. Moonshot uses `system` role, not `developer`.
- **`maxTokensField: "max_tokens"`** — All models. Moonshot uses `max_tokens` instead of `max_completion_tokens`.
- **`thinkingFormat: "zai"`** — Reasoning models (K2.6, K2.5, K2 Thinking). Sends `thinking: { type: "enabled" }` in the request body.
- **`supportsStore: false`** — All models. Moonshot doesn't support the `store` parameter.

### Patch Overrides

The `patch.json` file contains overrides that are applied on top of `models.json` data. This is useful for:
- Correcting API-derived values (e.g., marking a model as reasoning-capable)
- Adding compat settings that the API doesn't provide
- Overriding pricing when official rates change

## Model sync

Startup never waits on the network. pi starts with the cached catalog (`~/.pi/agent/cache/moonshot-models.json`,
falling back to the bundled `models.json`) and revalidates against `/v1/models` in the background — only when:

- a Moonshot API key is configured (no key, no request),
- the cache is older than 1 hour, missing, or was fetched with a different API key, and
- no other pi process is already refreshing it (a `moonshot-models.lock` file next to the cache).

So `/new`, `/reload`, `pi -p` and fan-out child agents share one cache instead of each calling the API; a
session that skips the fetch still picks up a cache another process refreshed. A failed refresh is retried after
5 minutes at the earliest. `PI_PROVIDER_SYNC_TTL_MS` changes the window (`0` revalidates on every session start).
Only a hash fingerprint of the key is stored (`moonshot-models.sync.json`), never the key itself.

## Updating Models

Run the update script to fetch the latest models from Moonshot's API:

```bash
export MOONSHOT_API_KEY=your-api-key
node scripts/update-models.js
```

This will:
1. Fetch models from `https://api.moonshot.ai/v1/models`
2. Preserve pricing and compat from existing `models.json`
3. Apply overrides from `patch.json`
4. Update `models.json` and the README model table

A GitHub Actions workflow runs this daily and creates a PR if models have changed.

## License

MIT
