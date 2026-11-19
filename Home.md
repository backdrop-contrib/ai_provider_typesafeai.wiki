## AI Provider TypeSafe AI

Connect Backdrop’s AI features to TypeSafe AI for structured judgments with probability scores. Use it to answer yes-or-no questions, choose a category, score an input, or check content for policy violations.

## Set up

1. Install and enable the provider module. Backdrop CMS 1.x, PHP 8.2 or later, and the AI module, plus the Key module.
2. Create a TypeSafe AI API key and save it as a Backdrop authentication key. Manage keys at `admin/config/system/keys`. [API credentials](https://console.typesafe.ai/keys)
3. Open **AI settings** at `admin/config/ai/settings`, enable the provider, select your authentication key, and save.
4. Choose a default decision or moderation model at `admin/config/ai/settings/defaults`.

## Try it

Start with a simple boolean or category question in a feature configured for Decisions. Use **Default models** at `admin/config/ai/settings/defaults` when the feature uses site-wide choices.

## Supported operations

| Operation | Supported | Notes |
|---|---|---|
| Decisions | Yes | `boolean`, `choice` and `score` questions via `decide()`; choice questions take `options`, score questions optional `levels` (2-10, low to high). |
| Moderation | Yes | Implemented as a single boolean decision; `score` is the probability of a violation. |
| Chat | No | |
| Completions | No | |
| Tool calling | No | |
| Vision | No | |
| Embeddings | No | |
| Image generation | No | |
| Speech-to-text | No | |
| Text-to-speech | No | |

## Models

The model list is fetched from TypeSafe AI's `/v1/models` endpoint, so new
models appear without a module update. When no model is chosen, the first
listed model is used. See https://docs.typesafe.ai/models.

The decision endpoint and request timeout are stored in
`ai_provider_typesafeai.settings` (`endpoint`, `timeout`).

## Troubleshooting

- If the model list is empty, check the key and access to the TypeSafe AI model endpoint.
- If a decision request fails validation, check that choice questions provide options and score levels are between 2 and 10.
- If a moderation result is surprising, review its violation probability along with the boolean judgment.

When reporting a problem, include the module version, operation, model ID, and error message. Remove credentials from logs before sharing. [Issue queue](https://github.com/backdrop-contrib/ai_provider_typesafeai/issues)
