## Obtaining API Keys

To use the plugin, you need API keys from your chosen AI provider and optionally from a search provider. Below are direct links and notes for each supported platform.

---

### AI Providers

| Platform | API Key Page | Free Tier | Notes |
|---|---|---|---|
| **OpenAI** | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) | Limited | Official API for GPT models. New accounts get limited free credits; practical use usually requires prepaid credits (≥$5). ChatGPT Plus is a separate product and does not include API access. |
| **Anthropic (Claude)** | [platform.claude.com/settings/keys](https://platform.claude.com/settings/keys) | Trial credit | Claude API via Claude Console. New accounts often receive a one-time ~$5 trial credit (region-dependent). Claude.ai Free/Pro/Max are chat products — no API keys there. |
| **Google Gemini** | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) | **Yes** | Free tier on Google AI Studio with generous token limits on many models. No credit card required for the free tier. One of the best no-cost options to start with. |
| **DeepSeek** | [platform.deepseek.com](https://platform.deepseek.com) | **Yes** | OpenAI-compatible API with very low token prices. New signups typically receive free tokens (~5M, valid ~30 days). No credit card required initially. Confirm current amounts in the console. |
| **OpenRouter** | [openrouter.ai/keys](https://openrouter.ai/keys) | **Yes** | Unified gateway to 400+ models. Free models available with rate limits (~50 req/day without credits). One API key routes to many providers. |
| **Groq** | [console.groq.com/keys](https://console.groq.com/keys) | **Yes** | Ultra-fast LPU inference. Free plan with model-specific rate limits (RPM/RPD/TPM). Paid Developer plan for higher limits. Great for getting started. |
| **Mistral AI** | [console.mistral.ai/api-keys](https://console.mistral.ai/api-keys) | **Yes** | European provider. Free mode by default (no credit card) for evaluation and prototyping with rate limits. |
| **Perplexity** | [console.perplexity.ai](https://console.perplexity.ai) | Pay-as-you-go | AI search / Sonar API, OpenAI-compatible. No free allowance documented; fund your account for API usage. Perplexity Pro subscription is separate from API billing. |
| **GigaChat (Sber)** | [developers.sber.ru/studio](https://developers.sber.ru/studio/) | **Yes** | Russian provider. Large free token buckets for individuals (hundreds of millions across models over 12 months). Requires Sber ID. Authentication: Authorization key → OAuth token. |
| **Alibaba Model Studio (Qwen)** | [modelstudio.console.alibabacloud.com](https://modelstudio.console.alibabacloud.com/) | **Yes** | Qwen models via DashScope/Model Studio. New users get free quota (~1M tokens/model, ~90 days) in eligible regions (Beijing/Singapore). Keys are region-specific. |
| **Azure OpenAI** | [portal.azure.com](https://portal.azure.com) → Azure OpenAI | Trial credit | Microsoft-hosted OpenAI models. Azure free accounts include $200 credit (30 days). Requires creating a resource, deploying a model, and getting the endpoint + key. Not a simple free LLM tier. |
| **Ollama** | N/A (local) | **Yes** | Runs models directly on your machine. No API key needed — use `"ollama"` as a placeholder in config. Point `base_url` at your Ollama host (e.g., `http://localhost:11434/v1`). |

> **Note:** Free tiers and policies change. Always check each platform's official documentation for current pricing before significant use.

---

### Search Providers

To enable web search features, configure at least one search API:

| Platform | API Key Page | Free Tier | Notes |
|---|---|---|---|
| **SerpAPI** | [serpapi.com/manage-api-key](https://serpapi.com/manage-api-key) | 250/month | Google Search results API. Sign up with Google or GitHub. Free plan: 250 searches/month at low throughput. |
| **Tavily** | [app.tavily.com](https://app.tavily.com) | **1,000/month** | AI-friendly search API built for agents and RAG. No credit card required for the free tier. |
| **Exa.ai** | [dashboard.exa.ai/api-keys](https://dashboard.exa.ai/api-keys) | $10/month credit | Semantic/neural web search for AI apps. $20 signup credits + $10/month free-tier credits, then pay-as-you-go. |
| **SearXNG** | N/A (self-hosted) | **Yes** | Open-source metasearch engine. Run your own instance (Docker recommended). No API key — just configure your instance URL. Free and private. |

> **Note:** When using the OpenAI Responses API (`responses` handler), built-in web search is handled directly by the API. No external search provider configuration is needed. See the [Configuration Reference](https://github.com/omer-faruq/assistant.koplugin/wiki/configuration).

---

### Quick Reference: Direct Links

| Provider | Console / Keys | Docs / Pricing |
|---|---|---|
| OpenAI | [API Keys](https://platform.openai.com/api-keys) | [Billing](https://platform.openai.com/settings/organization/billing) |
| Anthropic | [Keys](https://platform.claude.com/settings/keys) | [Console](https://platform.claude.com) |
| Google Gemini | [AI Studio](https://aistudio.google.com/apikey) | [API Docs](https://ai.google.dev/gemini-api/docs/api-key) |
| DeepSeek | [Platform](https://platform.deepseek.com) | [API Docs](https://api-docs.deepseek.com) |
| OpenRouter | [Keys](https://openrouter.ai/keys) | [Pricing](https://openrouter.ai/pricing) |
| Groq | [Console](https://console.groq.com/keys) | [Docs](https://console.groq.com/docs) |
| Mistral | [Console](https://console.mistral.ai/api-keys) | [La Plateforme](https://console.mistral.ai) |
| Perplexity | [Console](https://console.perplexity.ai) | [Docs](https://docs.perplexity.ai) |
| GigaChat | [Studio](https://developers.sber.ru/studio/) | [Docs](https://developers.sber.ru/docs/ru/gigachat/) |
| Alibaba/Qwen | [Get API Key](https://www.alibabacloud.com/help/en/model-studio/get-api-key) | [Free Quota](https://www.alibabacloud.com/help/en/model-studio/new-free-quota) |
| Azure OpenAI | [Portal](https://portal.azure.com) | [Create Resource](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/create-resource) |
| SerpAPI | [Manage Key](https://serpapi.com/manage-api-key) | [Pricing](https://serpapi.com/pricing) |
| Tavily | [Dashboard](https://app.tavily.com) | [Credits](https://docs.tavily.com/documentation/api-credits) |
| Exa | [API Keys](https://dashboard.exa.ai/api-keys) | [Pricing](https://exa.ai/pricing) |
