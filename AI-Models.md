# Choose a Model for KOReader

Most AI platforms offer a variety of models, each with different strengths. Model names often indicate whether they are optimized for speed—such as those labeled `-flash`, `-fast`, `-mini`, etc. When selecting a model for this plugin, prioritize **response speed**, as the core functionality revolves around text comprehension and contextual understanding rather than complex logical reasoning.

We do **not** recommend using reasoning-focused models. The reasoning process significantly increases response time and offers little benefit for the reading analytics tasks handled by this plugin.

Instead, choose one of the faster models, which are generally the most cost-effective. Many platforms even offer free access, which is often sufficient for personal reading use.

The following table lists common platforms and their recommended models:

| Platform                                                                      | Recommended Model                                                                         | Cost                | Free to Use | Notes                                                                                                       |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ------------------- | ----------- | ----------------------------------------------------------------------------------------------------------- |
| [Gemini](https://ai.google.dev/gemini-api/docs/models)                        | `gemini-2.5-flash`                                                                        | cost-efficient      | ✅           |                                                                                                             |
| [OpenAI](https://platform.openai.com/docs/models)                             | `gpt-5-nano`<br>`gpt-4o-mini-search-preview`                                                                              | varies              | ❌           | `gpt-4o-mini-search-preview` includes web search functionality to reach recent data                                                                                                            |
| [Mistral AI](https://docs.mistral.ai/getting-started/models/models_overview/) | `ministral-8b-latest`                                                                     | FREE                | ✅           |                                                                                                             |
| [Groq](https://console.groq.com/docs/models)                                  | `openai/gpt-oss-120b`<br>`moonshotai/kimi-k2-instruct`<br>`qwen/qwen3-32b`                | FREE                | ✅           | For `qwen/qwen3`, disable reasoning:<br>`additional_parameters = {reasoning_effort = "none"}`               |
| [OpenRouter](https://openrouter.ai/models?order=top-weekly&max_price=0)       | `deepseek/deepseek-chat-v3-0324:free`<br>`mistralai/mistral-small-24b-instruct-2501:free` | varies              | ✅           |                                                   