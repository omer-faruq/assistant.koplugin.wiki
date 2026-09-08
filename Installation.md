## Installation Guide

### Prerequisites

- [KOReader](https://github.com/koreader/koreader) installed on your device.
- An API key from at least one LLM provider (Anthropic, OpenAI, Gemini, DeepSeek, OpenRouter, Ollama, etc.). See [Obtaining API Keys](https://github.com/omer-faruq/assistant.koplugin/wiki/Obtaining-API-Keys).

### 1. Download the Plugin

- Visit the [GitHub Releases page](https://github.com/omer-faruq/assistant.koplugin/releases).
- Download the latest release ZIP file from the **Assets** section (named `assistant.koplugin-vX.Y.Z.zip`).

### 2. Install the Plugin

Extract the downloaded ZIP file. You will find a folder named `assistant.koplugin` inside. Place this entire folder into the `plugins` directory of your KOReader installation:

| Platform | Plugin Path |
|---|---|
| **Kobo** | `.adds/koreader/plugins/` |
| **Kindle** | `koreader/plugins/` |
| **PocketBook** | `applications/koreader/plugins/` |
| **Android** | `koreader/plugins/` |
| **Desktop (Linux/Mac/Windows)** | `koreader/plugins/` |

> On macOS, KOReader data is typically stored under `~/Library/Application Support/koreader/`.

After placing the folder, the full plugin path should look like: `<koreader-data>/plugins/assistant.koplugin/`

### 3. Configure the Plugin

All setup can be done directly from the KOReader UI — no configuration file needed.

**Providers:**

1. Go to `⚙ → AI Assistant → Settings → Provider API` and choose a preset (e.g. OpenAI, Gemini, Anthropic, DeepSeek, OpenRouter). For any other OpenAI-compatible endpoint, start from the `OpenAI` preset and update the URL.
2. Fill in the dialog:
   - **Provider Name** — the label shown in menus
   - **Base URL** — pre-filled by the preset, editable
   - **API Key** — your provider key
   - **Model** — type it manually, or tap **Browse Models** to fetch the list online and pick one
3. Tap **Test** to check the connection, then **OK** to save. The new provider becomes active right away.
4. To switch providers later, go to `⚙ → AI Assistant → Settings → Providers and Models` and select one. Only providers added from the UI can be edited or deleted.

**Web search keys (SerpAPI / Tavily / Exa / SearXNG):** available both via UI configuration (`Settings → WebSearch API`) and via the configuration file. In the Ask dialog, use the `🌐 Web Search` checkbox to enable it per question.

> **Tip — entering keys on e-ink:** save the key in a `.txt` file, send it to your reader, open it as a book, copy the key, then long-press the API Key field and paste. For very long URLs, save the provider with a short placeholder URL first, then reopen it with **Edit** and replace it with the full URL.

#### Optional (Advanced): Use `configuration.lua`

If you prefer to configure providers in a file, or need options not exposed in the UI (e.g. `additional_parameters`):

1. Inside the `assistant.koplugin` folder, you will find `configuration.sample.lua`. **Copy it to `configuration.lua`** in the same folder. Do not edit the sample file directly — it will be overwritten on updates.

2. Open `configuration.lua` and set up at least one provider with your API key. Here is a minimal working example:

```lua
local CONFIGURATION = {
    provider_settings = {
        openai = {
            default = true,
            model = "gpt-5.4-mini",
            base_url = "https://api.openai.com/v1",
            api_key = "your-openai-api-key",
        },
    },
}

return CONFIGURATION
```

> **Naming pattern**: Configuration keys follow the format `{handler}_{description}`. The part before the first underscore selects the API handler. For example, `openai_perplexity` uses the `openai` handler for the Perplexity API. This allows multiple profiles for the same handler. Only four handlers accept new configurations: `openai`, `anthropic`, `gemini`, `responses` — any OpenAI-compatible endpoint (DeepSeek, OpenRouter, Ollama, Mistral, ...) uses the `openai` handler with its own `base_url`.

#### Using OpenAI-Compatible APIs

The plugin supports any OpenAI-compatible API through a flexible naming pattern. Configuration keys follow the format `{handler}_{description}`, where:
- **handler**: The API handler to use (e.g., `openai`, `anthropic`, `gemini`)
- **description**: Any descriptive name for your configuration (e.g., `perplexity`, `grok`, `local`)

**Examples:**
- `openai_perplexity` → uses the `openai` handler for Perplexity API
- `openai_grok` → uses the `openai` handler for Grok API
- `anthropic_websearch` → uses the `anthropic` handler with web search enabled

You can create multiple configurations using the same handler with different settings. The part before the first underscore determines which handler is used.

In the UI, this is the same as picking the `OpenAI` preset and replacing the Base URL — use `Clear` to start from a blank URL if needed.

Here is another minimal example using Gemini (either example alone is enough to get started):

```lua
local CONFIGURATION = {
    provider_settings = {
        gemini = {
            model = "gemini-2.5-flash",
            base_url = "https://generativelanguage.googleapis.com/v1beta/models/",
            api_key = "your-gemini-api-key",
        },
    },
}

return CONFIGURATION
```

For a complete list of supported providers and all available options, see the [Configuration Reference](https://github.com/omer-faruq/assistant.koplugin/wiki/configuration).

### 4. Restart KOReader

After placing the plugin, restart KOReader. The "AI Assistant" menu item appears under `Tools → AI Assistant`.

### Keeping the Plugin Updated

The plugin includes a built-in update checker. When a new version is available on GitHub, you will receive a notification and can install the update directly from within KOReader (OTA update). The `configuration.lua` file is preserved during updates.

If you prefer to update manually, repeat steps 1–2 above — overwrite the `assistant.koplugin` folder with the new version. Your `configuration.lua` will not be affected as long as you only replace the plugin files (do not delete the folder first).

### Troubleshooting

- **"No provider set up yet"**: no provider is configured. Add one from `⚙ → AI Assistant → Settings → Provider API` (see step 3 above), or define one in `configuration.lua`.
- **Connection test fails or API errors**: verify your `api_key` and `base_url`. Some providers require the URL to end with `/v1`; the **Test** button in the provider dialog shows the exact request and response to help diagnose.
- **"Configuration not found"**: only appears when using the Translate-gesture override before any setup. Add a provider first (see step 3 above).
