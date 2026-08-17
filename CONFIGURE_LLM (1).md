# Configure Waymark with OpenRouter or Grok

Waymark supports three server-side providers through the same validated itinerary contract:

| Provider | `LLM_PROVIDER` | API key | Default model |
| --- | --- | --- | --- |
| OpenRouter + Grok | `openrouter` | `OPENROUTER_API_KEY` | `x-ai/grok-4.6` |
| Direct xAI / Grok | `xai` | `XAI_API_KEY` | `grok-4.6` |
| Direct OpenAI | `openai` | `OPENAI_API_KEY` | `gpt-5.6` |

Never add a real key to source control, browser code, or a variable beginning with `VITE_` or `NEXT_PUBLIC_`.

## Recommended: OpenRouter with Grok

```dotenv
LLM_PROVIDER=openrouter
OPENROUTER_API_KEY=replace_with_your_key
OPENROUTER_MODEL=x-ai/grok-4.6
APP_URL=http://localhost:3000
```

OpenRouter uses `https://openrouter.ai/api/v1/chat/completions`. Waymark requests strict `json_schema` output and sets `provider.require_parameters=true`, preventing routing to an endpoint that cannot honor Structured Outputs.

## Direct Grok through xAI

```dotenv
LLM_PROVIDER=xai
XAI_API_KEY=replace_with_your_key
XAI_MODEL=grok-4.6
```

xAI uses `https://api.x.ai/v1/chat/completions` with the same strict JSON Schema. The response is still validated independently with Zod before it reaches React.

## Copy-ready prompt for a coding agent

```text
Configure this Waymark project to use an OpenAI-compatible LLM provider securely.

Requirements:
1. Keep every API key server-side. Never expose a key through VITE_, NEXT_PUBLIC_, React source, localStorage, or the response payload.
2. Read LLM_PROVIDER from the server environment. Supported values must be openrouter, xai, and openai.
3. For openrouter:
   - Endpoint: https://openrouter.ai/api/v1/chat/completions
   - Key: OPENROUTER_API_KEY
   - Model: OPENROUTER_MODEL, default x-ai/grok-4.6
   - Send HTTP-Referer and X-OpenRouter-Title attribution headers.
   - Use response_format.type=json_schema with strict=true.
   - Set provider.require_parameters=true so only compatible endpoints are selected.
4. For direct xAI/Grok:
   - Endpoint: https://api.x.ai/v1/chat/completions
   - Key: XAI_API_KEY
   - Model: XAI_MODEL, default grok-4.6
   - Use response_format.type=json_schema with strict=true.
5. For OpenAI:
   - Endpoint: https://api.openai.com/v1/responses
   - Key: OPENAI_API_KEY
   - Model: OPENAI_MODEL, default gpt-5.6
   - Use Responses API text.format with strict json_schema.
6. Preserve Waymark's existing itinerary schema and system prompt.
7. After provider output extraction, parse JSON and validate with the existing Zod itinerary schema. Never render raw model text.
8. Preserve the existing 28-second server timeout, 30-second browser timeout, rate-limit handling, friendly errors, cancellation, and stale-response protection.
9. Return HTTP 503 when the selected provider or its key is not configured.
10. Update .env.example and README with all three configurations, but never include a real secret.
11. Run the production build and automated tests after the change.
```

## Verification

After setting one provider locally:

```bash
npm install
npm run dev
```

Describe a trip and select **Build my trip**. A successful response must pass server-side and browser-side validation before the itinerary appears.
