## Configuration Reference: `configuration.lua`

This document details how to extensively customize the plugin's behavior using the `configuration.lua` file. This file allows users to tailor AI providers, display preferences, and custom actions to their specific needs.

A [sample `configuration.lua` file](https://raw.githubusercontent.com/omer-faruq/assistant.koplugin/refs/heads/main/configuration.sample.lua) is available for reference, which includes all available options.

### File Structure

The `configuration.lua` file follows this basic structure:

```lua
local CONFIGURATION = {
    -- No `provider` key needed: the active profile is the one marked with
    -- `default = true` below (switch profiles anytime from the plugin's Settings UI).

    provider_settings = {
        -- Provider-specific configurations
    },

    -- Optional features and display preferences
    features = {
        -- Feature-specific settings
        prompts = {
            -- Custom prompt definitions
        },
        book_level_prompts = {
            -- Custom book-level prompt definitions
        }
    }
}

return CONFIGURATION
```

### Key Configuration Sections

#### 1. AI Provider Selection

The plugin supports multiple AI providers, each with distinct settings and profiles.

*   **`provider`** (optional override): If set (e.g. `provider = "openai"` or `provider = "openai_grok"`), it takes precedence over the `default = true` profile. The full fallback order is: saved UI selection → `provider` → profile with `default = true` → any enabled profile.
    *   **Naming Pattern**: Configuration keys follow the format `{handler}_{description}`. The part BEFORE the first underscore determines which API handler is used. The part AFTER the underscore is just a descriptive name. This allows multiple configurations using the same handler with different models, endpoints, or parameters.
        *   Example: `openai_perplexity` → uses `openai` handler for Perplexity API
        *   Example: `openai_grok` → uses `openai` handler for Grok API
        *   Example: `anthropic_websearch` → uses `anthropic` handler with custom settings
    *   To switch between profiles in the UI, use the provider switch in plugin settings (a profile is hidden only when `visible = false`).

*   **`provider_settings`**: This table contains detailed configurations for each AI provider profile.
    *   **Common Parameters**:
        *   `default = true` (optional): Marks the default profile. It applies when neither the saved UI selection nor the top-level `provider` selects a profile.
        *   `visible = true` (optional): If set to `false`, this profile will not be shown in the provider switch UI.
        *   `display_name = "My Label"` (optional): Shown in menus and the provider switch instead of the raw config key. Useful to tell apart multiple profiles using the same handler.
        *   `model`: The specific AI model to use (e.g., `"gpt-5.4-mini"`, `"claude-3-5-haiku-latest"`).
        *   `base_url`: The API endpoint URL for the provider.
        *   `api_key`: Your authentication key for the API. **Keep your API keys secure.**
        *   `additional_parameters`: A table for any other provider-specific parameters (e.g., `temperature`, `max_tokens`).

#### 2. Provider Configuration Examples

##### OpenAI (Chat Completions API)
```lua
openai = {
    display_name = "OpenAI",
    default = true,
    visible = true,
    model = "gpt-5.4-mini",
    base_url = "https://api.openai.com/v1",
    api_key = "your-openai-api-key",
    additional_parameters = {
        temperature = 0.7,
        max_tokens = 4096
    }
}
```

##### OpenAI Responses API (Newer `/v1/responses` endpoint)
The `responses` handler uses OpenAI's newer Responses API with built-in tools. Built-in `web_search`: select **Model Built-In** as the web search engine in Settings (no external search API key needed — the API handles search directly).

Supported `additional_parameters`: `temperature`, `top_p`, `max_output_tokens`, `max_tokens`, `reasoning`, `reasoning_effort`, `store`.

```lua
responses_openai = {
    display_name = "OpenAI Responses",
    visible = false,
    model = "gpt-4o-mini",
    base_url = "https://api.openai.com/v1",
    api_key = "your-openai-api-key",
    additional_parameters = {
        -- temperature = 0.7,
        -- max_output_tokens = 4096,  -- use max_output_tokens instead of max_tokens
        -- reasoning = { effort = "medium" }, -- for reasoning models (o1, o3, etc.)
        -- store = true,  -- store the response for use in the OpenAI dashboard
    }
}
```

You can also use the Responses API via OpenRouter:
```lua
responses_openrouter = {
    display_name = "OpenRouter Responses",
    visible = false,
    model = "openai/gpt-oss-20b",
    base_url = "https://openrouter.ai/api/v1",
    api_key = "your-openrouter-api-key",
    additional_parameters = {
        max_output_tokens = 4096,
    }
}
```

##### Anthropic (Claude)
```lua
anthropic = {
    display_name = "Claude",
    visible = true,
    model = "claude-3-5-haiku-latest",
    base_url = "https://api.anthropic.com/v1",
    api_key = "your-anthropic-api-key",
    additional_parameters = {
        anthropic_version = "2023-06-01",
        max_tokens = 4096
    }
}
```

##### Anthropic with Built-in Web Search
```lua
anthropic_websearch = {
    display_name = "Claude Web Search",
    visible = false,
    model = "claude-3-5-haiku-latest",
    base_url = "https://api.anthropic.com/v1",
    api_key = "your-anthropic-api-key",
    additional_parameters = {
        anthropic_version = "2023-06-01",
        max_tokens = 4096,
        tools = {
            {
                type = "web_search_20250305",
                name = "web_search",
                max_uses = 5,
            },
        }
    }
}
```

##### Google Gemini
```lua
gemini = {
    display_name = "Gemini",
    model = "gemini-flash-latest",
    base_url = "https://generativelanguage.googleapis.com/v1beta/models/",
    api_key = "your-gemini-api-key",
    additional_parameters = {
        -- temperature = 0.7,
        -- maxOutputTokens = 1048576,
        -- Set to 0 to disable thinking. Recommended for gemini-2.5-* and newer,
        -- where thinking is enabled by default.
        thinking_budget = 0,
    }
}
```

##### Gemma (via Gemini or OpenAI-Compatible API)
Use the `gemini_*` or `openai_*` key form (the bare `gemma` key is legacy). For Gemma 4, Google's OpenAI-compatible endpoint is recommended:

```lua
openai_gemma4 = {
    display_name = "Gemma 4",
    visible = false,
    model = "gemma-4-31b-it",
    base_url = "https://generativelanguage.googleapis.com/v1beta/openai",
    api_key = "your-gemini-api-key",
}
```

**Option 2: native Gemini API**
```lua
gemini_gemma4 = {
    display_name = "Gemma 4",
    model = "gemma-4-31b-it",
    base_url = "https://generativelanguage.googleapis.com/v1beta/models/",
    api_key = "your-gemini-api-key",
    additional_parameters = {
        thinkingConfig = { thinkingLevel = "minimal" },
    }
}
```

**Option 3: Ollama or other OpenAI-compatible API (for Gemma 2)**
```lua
openai_gemma_ollama = {
    display_name = "Gemma 2 (Ollama)",
    model = "gemma-2-9b-it",
    base_url = "http://localhost:11434/v1",
    api_key = "ollama",
    additional_parameters = {
        temperature = 0.7,
        max_tokens = 4096
    }
}
```

##### DeepSeek (OpenAI-Compatible Example)
Most providers use the OpenAI-compatible handler. The configuration is essentially the same across providers — just swap `model`, `base_url`, and `api_key`. Here's DeepSeek as a representative example:

```lua
openai_deepseek = {
    display_name = "DeepSeek",
    visible = false,
    model = "deepseek-v4-flash",
    base_url = "https://api.deepseek.com/v1",
    api_key = "your-deepseek-api-key",
    additional_parameters = {
        temperature = 0.7,
        max_tokens = 4096,
        -- Disable thinking mode for faster responses:
        -- thinking = { type = "disabled" },
    }
}
```

##### DeepSeek (Responses API)
DeepSeek also speaks the Responses API (`POST /responses`, stateless — send full history each turn). See the [DeepSeek docs](https://api-docs.deepseek.com/api/create-response/).

```lua
responses_deepseek = {
    display_name = "DeepSeek Responses",
    visible = false,
    model = "deepseek-v4-flash",
    base_url = "https://api.deepseek.com/v1",
    api_key = "your-deepseek-api-key",
    additional_parameters = {
        -- temperature = 0.7,  -- has no effect in thinking mode
        -- max_output_tokens = 4096,  -- use max_output_tokens instead of max_tokens
        -- reasoning = { effort = "none" },  -- none/minimal/low/medium/high/xhigh/max
    }
}
```

DeepSeek offers server-side web search via its built-in `web_search` tool — select **Model Built-In** in Settings to use it.

##### Other OpenAI-Compatible Providers

The plugin also supports these providers out of the box. All follow the same pattern — configure `model`, `base_url`, `api_key`, and `additional_parameters` as needed.

*   **OpenRouter** — `openai_openrouter`, `model = "google/gemini-2.0-flash-exp:free"`, `base_url = "https://openrouter.ai/api/v1"`. Supports optional [reasoning tokens](https://openrouter.ai/docs/use-cases/reasoning-tokens) via `reasoning = { effort = "high" }` or `reasoning = { max_tokens = 2000 }`.
*   **xAI Grok** — `openai_grok`, `model = "grok-4-latest"`, `base_url = "https://api.x.ai/v1"`
*   **Groq** — `openai_groq`, `model = "llama-3.3-70b-versatile"`, `base_url = "https://api.groq.com/openai/v1"`. For Qwen models, add `reasoning_effort = "none"` to disable reasoning.
*   **Mistral** — `openai_mistral`, `model = "mistral-small-latest"`, `base_url = "https://api.mistral.ai/v1"`
*   **Perplexity** — `openai_perplexity`, `model = "sonar-pro"`, `base_url = "https://api.perplexity.ai"`. Also has a reasoning variant: `openai_perplexity_reasoning` with `model = "sonar-reasoning-pro"`.
*   **Ollama** (local) — `openai_ollama`, `model = "your-preferred-model"`, `base_url = "your-ollama-api-endpoint"`, `api_key = "ollama"`
*   **GigaChat** — OAuth-based: set `auth_url` (OAuth token endpoint) in addition to `base_url`, with `api_key` holding the Basic-auth credential.
*   **Alibaba Cloud Model Studio (Qwen)** — `openai_modelstudio`, `model = "qwen3.6-flash"`. Supports `enable_thinking = false` to disable reasoning.
*   **Azure OpenAI** — `openai_azure`: set `base_url` to your deployment endpoint and `model` to your deployment name, with `temperature` and `max_tokens` inside `additional_parameters`.

#### 3. External Search API Configuration

The plugin supports tool-calling web search via external search APIs. Configure at least one to enable web search functionality.

##### SerpAPI
Free tier: 250 searches/month. [https://serpapi.com/](https://serpapi.com/)
```lua
serpapi = {
    api_key = "your-serp-api-key"
}
```

##### Tavily
Free tier: 1000 searches/month. [https://www.tavily.com/](https://www.tavily.com/)
```lua
tavilyapi = {
    api_key = "your-tavily-api-key"
}
```

##### SearXNG (Self-hosted, open source)
[https://github.com/searxng/searxng](https://github.com/searxng/searxng)
```lua
searxngapi = {
    base_url = "https://your-searxng-address"
    -- no API key needed
}
```

##### Exa.ai (Semantic search)
Free tier: 100 searches/month. [https://exa.ai/](https://exa.ai/)
```lua
exaapi = {
    api_key = "your-exa-api-key"
}
```

> **Note:** When using the OpenAI Responses API (`responses` handler), built-in web search is handled directly by the API (select **Model Built-In** in Settings). No external search API configuration is required in that case.

#### 4. `features` Section (Optional Features)

The `features` table controls various optional functionalities and display preferences of the plugin.

##### Display Settings
*   **`hide_highlighted_text = false`**: Set to `true` to hide the highlighted text at the top of the AI response display.
*   **`hide_long_highlights = true`**: If `true`, hides highlighted text longer than `long_highlight_threshold`.
*   **`long_highlight_threshold = 500`**: The character count considered "long" for `hide_long_highlights`.
*   **`system_prompt = "You are a helpful AI assistant. Always respond in Markdown format."`**: Custom system prompt for the main "Ask" button. Set to `nil` to disable and use the default.

##### Updates
*   **`updater_disabled = false`**: Set to `true` to disable the update check.
*   **`update_check_url`**: URL for checking latest release (defaults to GitHub releases API).
*   **`ota_github_base = "https://github.com"`**: GitHub proxy base URL for OTA updates.
*   **`ota_github_repo = "omer-faruq/assistant.koplugin"`**: GitHub repository for OTA updates.

##### Analysis & Logging
*   **`default_folder_for_logs = nil`**: Set the default folder for auto-saved logs. `nil` uses the same folder as the book. Examples: `"/mnt/onboard/logs/"` for Kobo, `"/mnt/us/documents/logs/"` for Kindle.
*   **`max_text_length_for_analysis = 100000`**: Max text length to use on X-Ray/Recap/Book analysis.
*   **`max_page_size_for_analysis = 250`**: Maximum page size for page-based documents (e.g., PDF) in analysis.
*   **`max_page_context_chars = 6000`**: Character budget for nearby-page context included in analysis.

##### AI Recap Configuration (`recap_config`)
Override the default recap prompt:
```lua
recap_config = {
    system_prompt = "",
    user_prompt = ""
}
```

Supported placeholders: `{title}`, `{author}`, `{progress}`.

Similarly, you can customize other book-level prompts using the same pattern:
*   `xray_config` — For X-Ray button
*   `book_info_config` — For Book Information button
*   `annotations_config` — For "Highlight & Note Analysis" button
*   `summary_using_annotations_config` — For "Summary Using Highlights & Notes" button

#### 5. Term X-Ray & LexRank Configuration

Term X-Ray uses the LexRank algorithm to identify and rank important sentences, providing intelligent context for AI analysis of characters, objects, places, concepts, and other terms.

##### Context Expansion
Controls how many surrounding sentences are included around matching sentences:
*   **`term_xray_context_sentences_before = 5`**: Sentences to include BEFORE matching sentences (captures descriptions, setup).
*   **`term_xray_context_sentences_after = 5`**: Sentences to include AFTER matching sentences (captures effects, consequences).

These help capture pronouns and narrative context that the LLM needs for complete analysis. Increase to 3+ for complex magic systems or concepts; decrease to 1 for quick summaries.

##### LexRank Algorithm Settings
*   **`lexrank_max_sentences = 2500`**: How many sentences to process. Suggested values: 1000–2000 (fast), 2500 (recommended), 5000+ (exhaustive).
*   **`lexrank_min_selection_percentage = 0.99`**: What percentage of high-ranking sentences should be selected? 0.70 = conservative, 0.90 = balanced, 0.99 = comprehensive.
*   **`lexrank_max_selection_percentage = 1.0`**: Upper bound on sentence selection. 0.85 = conservative, 1.0 = includes all available context.

##### LexRank Relevance Thresholds
*   **`lexrank_threshold_term_specific = 0.01`**: Relevance threshold for sentences containing the searched term. Lower = more inclusive. Range: 0.005 (exhaustive) to 0.05 (strict).
*   **`lexrank_threshold_general = 0.01`**: Relevance threshold for general context sentences. Same range as above.
*   **`lexrank_threshold_very_inclusive = 0.005`**: Fallback threshold when not enough sentences are found. Very permissive.

##### Term-Specific Context
*   **`term_filter_context_window = 15`**: How many surrounding sentences to include around term mentions. 5 = minimal, 10 = moderate, 15+ = extensive (full scene/paragraph).
*   **`term_xray_max_characters = 100000`**: Hard character limit for total context sent to LLM. Controls token usage. 50000 ≈ 12k tokens, 100000 ≈ 25k tokens (recommended), 200000 ≈ 50k tokens.

#### 6. `prompts` (Custom Quick-Action Buttons)

This sub-section within `features` defines custom buttons and their associated AI prompts, allowing for quick access to specific AI functionalities.

*   **Structure**: Each entry under `prompts` is an object with a unique `prompt_id`.
*   **Parameters**:
    *   `text = "Prompt Title"`: The text displayed on the custom button in the UI.
    *   `order = 50`: An integer to adjust the display order. Lower numbers appear first.
    *   `visible = true`: Set to `false` to hide the prompt from all popups.
    *   `show_on_main_popup = true`: Whether the prompt appears in the main popup.
    *   `show_on_dictionary_popup = true`: Whether the prompt appears in the dictionary popup (max 3 including built-in ones).
    *   `system_prompt = "You are a helpful assistant."`: A specific system prompt for this custom button.
    *   `user_prompt = "describe the following text in detail: {highlight}"`: The user prompt template.

*   **Available Placeholders for `user_prompt`**:
    *   `{title}`: Book title from metadata.
    *   `{author}`: Book author from metadata.
    *   `{highlight}`: The currently selected/highlighted text.
    *   `{language}`: The response language from plugin settings.
    *   `{user_input}`: User input from the input dialog.
    *   `{progress}`: The reading progress percentage.
    *   `{chapter}`: The current chapter title.

**Example:**
```lua
prompts = {
    -- Hide unwanted built-in prompts:
    -- simplify = { visible = false },

    -- Add a custom prompt:
    myprompt = {
        text = "Prompt Title",
        order = 50,
        show_on_main_popup = true,
        system_prompt = "you are a helpful assistant.",
        user_prompt = "describe the following text in detail: {highlight}",
    },
}
```

#### 7. `book_level_prompts` (Book-Level Custom Actions)

You can add new actions under the Assistant Menu:

```lua
book_level_prompts = {
    custom_feature_prompt_1 = {
        visible = true,                          -- mandatory
        type = "feature",                        -- mandatory
        text = "Title of Custom Prompt 1",       -- visible on the menu
        description = "Description for Custom Prompt 1",
        loading_message = "Loading Custom Prompt 1...",
        use_book_text = true,                    -- optional: include full book text
        use_highlight_without_notebook = true,   -- optional: include highlights (no notebook)
        use_highlight_with_notebook = false,      -- optional: include highlights with notebook context
        system_prompt = "You are a helpful assistant. Always respond in Markdown format.",
        user_prompt = [[
I am reading {title} from {author}, up to now read {progress}%.
Create ten questions using the book text.
Try to have half of it from the highlights.
Answer in {language}.]],
    },
}
```

Place `book_level_prompts` inside the `features` section (below the `prompts` section).

Available placeholders for `user_prompt`: `{title}`, `{author}`, `{language}`, `{user_input}`, `{progress}`.
