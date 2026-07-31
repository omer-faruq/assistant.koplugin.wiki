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

### 3. Create the Configuration File

The plugin requires a `configuration.lua` file with your API keys.

1. Inside the `assistant.koplugin` folder, you will find `configuration.sample.lua`. **Copy it to `configuration.lua`** in the same folder. Do not edit the sample file directly — it will be overwritten on updates.

2. Open `configuration.lua` and set up at least one provider with your API key. Here is a minimal working example:

```lua
local CONFIGURATION = {
    provider = "gemini",

    provider_settings = {
        gemini = {
            model = "gemini-flash-latest",
            base_url = "https://generativelanguage.googleapis.com/v1beta/models/",
            api_key = "your-gemini-api-key",
        },
    },
}

return CONFIGURATION
```

> **Naming pattern**: Configuration keys follow the format `{handler}_{description}`. The part before the first underscore selects the API handler. For example, `openai_perplexity` uses the `openai` handler for the Perplexity API. This allows multiple profiles for the same handler.

For a complete list of supported providers and all available options, see the [Configuration Reference](https://github.com/omer-faruq/assistant.koplugin/wiki/configuration).

### 4. Restart KOReader

After placing the plugin and configuration file, restart KOReader. The "AI Assistant" menu item should appear in the top menu or the Tools menu.

### Keeping the Plugin Updated

The plugin includes a built-in update checker. When a new version is available on GitHub, you will receive a notification and can install the update directly from within KOReader (OTA update). The `configuration.lua` file is preserved during updates.

If you prefer to update manually, repeat steps 1–2 above — overwrite the `assistant.koplugin` folder with the new version. Your `configuration.lua` will not be affected as long as you only replace the plugin files (do not delete the folder first).

### Troubleshooting

- **"Configuration not found" error**: Make sure `configuration.lua` exists in the `assistant.koplugin` folder and contains valid Lua syntax.
- **"No valid model provider found"**: Check that at least one provider is defined in `provider_settings` and the `provider` key matches one of them.
- **API errors**: Verify your `api_key` and `base_url` are correct. Some providers require the URL to end with `/v1`.
