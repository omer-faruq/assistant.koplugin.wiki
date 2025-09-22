## Configuration Reference: `configuration.lua`

This document details how to extensively customize the plugin's behavior using the `configuration.lua` file. This file allows users to tailor AI providers, display preferences, and custom actions to their specific needs.

A [sample `configuration.lua` file](https://raw.githubusercontent.com/omer-faruq/assistant.koplugin/refs/heads/main/configuration.sample.lua) is available for reference, which includes all available options.

### File Structure

The `configuration.lua` file follows this basic structure:

```lua
local CONFIGURATION = {
    provider_settings = {
        -- Provider-specific configurations
    },

    -- Optional features and display preferences
    features = {
        -- Feature-specific settings
        prompts = {
            -- Custom prompt definitions
        }
    }
}

return CONFIGURATION
```

### Key Configuration Sections

#### 1. AI Provider Selection and Settings

The plugin supports multiple AI providers, each with distinct settings and profiles.

*   **`provider`**: This top-level setting determines which AI provider profile will be used by default.
    *   **Syntax**: `provider = "openai"` or `provider = "openai_grok"`
    *   **Profile Naming**: If a provider name contains an underscore (e.g., `openai_grok`), the first part (`openai`) is used as the handler, and the full name (`openai_grok`) refers to a specific profile under that handler. This allows for multiple configurations (profiles) for the same underlying API handler.
    *   **UI Selection**: There is a planned feature to switch between different model profiles directly in the UI (currently not implemented).

*   **`provider_settings`**: This table contains detailed configurations for each AI provider profile.
    *   **Structure**: Each key within `provider_settings` corresponds to a provider profile (e.g., `openai`, `openai_grok`).
    *   **Defaults**: Settings here override the default values defined in `api_handlers/defaults.lua`.
    *   **Common Parameters**:
        *   `default = true` (optional): If the top-level `provider` is not explicitly set, the plugin will attempt to find a profile with `default = true`.
        *   `visible = true` (optional): If set to `false`, this profile will not be shown in the profile switch UI.
        *   `model`: The specific AI model to be used (e.g., `"api-model"`, `"grok-3-mini-fast"`).
        *   `base_url`: The API endpoint URL for the provider.
        *   `api_key`: Your authentication key for the API. **Remember to keep your API keys secure.**
        *   `additional_parameters`: A table for any other provider-specific parameters.

    **Example:**
    ```lua
    provider = "openai_grok", -- This profile will be active

    provider_settings = {
        openai = {
            default = true,
            visible = true,
            model = "api-model",
            base_url = "URL_to_API",
            api_key = "your-api-key",
            additional_parameters = {
              --.. other parameters
            }
        },
        openai_grok = { -- Utilizes the OpenAI handler but for the Grok API
            model = "grok-3-mini-fast", -- See: https://x.ai/api
            base_url = "https://api.x.ai/v1/chat/completions",
            api_key = "your-grok-api-key",
        },
        -- ... other AI providers (e.g., anthropic, gemini, openrouter, deepseek, ollama)
    },
    ```

#### 2. `features` Section (Optional Features)

The `features` table controls various optional functionalities and display preferences of the plugin.

*   **`hide_highlighted_text = false`**: Set to `true` to hide the highlighted text at the top of the AI response display.
*   **`hide_long_highlights = true`**: If `true`, hides highlighted text longer than `long_highlight_threshold`.
*   **`long_highlight_threshold = 500`**: The character count considered "long" for `hide_long_highlights`.
*   **`max_display_user_prompt_length = 100`**: Maximum characters of the user's prompt to display in the result window. Set to `0` or `nil` for no limit.
*   **`system_prompt = "You are a helpful assistant..."`**: Custom system prompt for the main "Ask" button. Set to `nil` to disable and use the default.
*   **`render_markdown = true`**: Enables Markdown rendering for AI responses for improved readability.
*   **`updater_disabled = false`**: Set to `true` to disable the update check functionality.

#### 3. `recap_config` (AI Recap Configuration)

This sub-section within `features` allows for specific customization of the AI recap functionality.

*   **`system_prompt = "You are a book recap giver with entertaining tone..."`**: Custom system prompt for AI recaps.
*   **`user_prompt = "{title} by {author} that has been {progress}% read..."`**: Custom user prompt template. This template supports placeholders:
    *   `{title}`: Book title from metadata.
    *   `{author}`: Book author from metadata.
    *   `{progress}`: Reading progress percentage.
*   **`language = "Turkish"`**: Sets the language for recap responses. If not set, it falls back to `dictionary_translate_to`.
* Similarly you can customize other book-level prompts as well. Instead of `recap_config` you should use: 

   * `xray_config`: For X-ray button 
   * `book_info_config`:  For Book Information button
   * `annotations_config` :  For "Highlight & Note Analysis" button 
   * `summary_using_annotations_config`:  For "Summary Using Highlights & Notes" button 



#### 4. `prompts` (Custom Button Actions)

This sub-section within `features` defines custom buttons and their associated AI prompts, allowing for quick access to specific AI functionalities.

*   **Structure**: Each entry under `prompts` is an object with a unique `prompt_id`.
*   **`prompt_id`**: A unique identifier for your custom prompt (e.g., `summary_prompt`, `explain_term`).
*   **Parameters**:
    *   `text = "prompt_name"`: The text displayed on the custom button in the UI.
    *   `order = 1`: An integer to adjust the display order of custom buttons. Lower numbers appear first.
    *   `system_prompt = "You are a helpful assistant that ...."`: A specific system prompt for this custom button. If not set, it defaults to `"You are a helpful assistant."`.
    *   `user_prompt = "Please ... in {language}: "`: The user prompt template for this custom button.
*   **Available Placeholders for `user_prompt`**:
    *   `{title}`: Book title from metadata.
    *   `{author}`: Book author from metadata.
    *   `{highlight}`: The currently selected/highlighted text.
    *   `{language}`: The `response_language` variable defined in the main `features` section.
    *   `{user_input}`: User input from the input dialog
    *   `{progress}` : The progress percentage of the book
*   **Main Popup Display**: Custom buttons defined here can also be configured to display on the main popup, providing quick actions without entering the full assistant menu. (See `order` for arrangement).

    **Example:**
    ```lua
    prompts = {
        summary_prompt = {
            text = "Summarize",
            order = 1,
            system_prompt = "You are a concise summarizer.",
            user_prompt = "Summarize the following in {language}: {highlight}"
        },
        explain_term = {
            text = "Explain Term",
            order = 2,
            user_prompt = "Explain this term in simple {language}: {highlight}"
        },
        -- ... other custom prompts
    }
    ```
#### 5. Book-Level Custom Prompts
You can add new actions under the Assistant Menu like below:

        book_level_prompts = {         
            custom_feature_prompt_1 = {
                visible = true,                         --mandatory
                use_book_text = true,                   --optional 
                use_highlight_without_notebook = true,  --optional
                use_highlight_with_notebook =false,    --optional
                type="feature",                        --mandatory
                text= "Title of Custom Prompt 1",      -- will be visible on the menu
                description = "Description for Custom Prompt 1",
                loading_message = "Loading Custom Prompt 1...",
                system_prompt = "You are a helpful assistant. Always respond in Markdown format.",
                user_prompt =[[
                I am reading {title} from {author}, up to now read {progress}%.
                Create ten questions using the book text. 
                Try to have half of it from the highlights. 
                Answer in {language}.]],
            },
        }


You should have the `book_level_prompts` inside the `features` section. (You can add it below the `prompts` section.)

