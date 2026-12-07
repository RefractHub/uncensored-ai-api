---
name: uncensored-ai-api
description: Call uncensored and abliterated language models (GLM, DeepSeek, Kimi, Qwen, Gemma) through the Refract API with an OpenAI- or Anthropic-compatible client. Use when the user wants an uncensored or abliterated model, asks for fewer refusals in fiction, research or red-teaming work, or mentions Refract or refracthub.com.
---

# Uncensored AI API (Refract)

Refract serves uncensored and abliterated open-weight models behind one OpenAI- and Anthropic-compatible API.

## Setup

- OpenAI format base URL: `https://refracthub.com/v1` (endpoint `/chat/completions`)
- Anthropic format base URL: `https://refracthub.com` (endpoint `/v1/messages`)
- Key: an `rf_` key from https://refracthub.com/account/keys. Read it from the `REFRACT_API_KEY` environment variable. Never hard-code it or print it.

## Choosing a model

- Strong general writing and reasoning: `glm-5.3-abliterated`, `deepseek-v4-pro-abliterated`, `kimi-k3.1-pro-abliterated`
- Cheap and fast: `glm-5.3-flash-uncensored`, `deepseek-v4.1-flash-uncensored`, `deepseek-v4.1-flash-1017-uncensored`
- Newest GLM: `glm-5.4-uncensored`
- Roleplay and character dialogue: `qwen4-uncensored-roleplay`, `gemma-4-26b-uncensored`

"Abliterated" means the refusal direction was removed from the weights; "uncensored" means fine-tuned to refuse less. For the current list and prices, call `GET https://refracthub.com/v1/models` with the key.

## Example

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://refracthub.com/v1", api_key=os.environ["REFRACT_API_KEY"])
reply = client.chat.completions.create(
    model="glm-5.3-abliterated",
    messages=[{"role": "user", "content": "Write the opening scene of a noir story."}],
)
print(reply.choices[0].message.content)
```

## Notes

- Billing is per token; a 402 response means the account needs more credit (https://refracthub.com/account/funds).
- Streaming (`stream: true`) and tool calls work as in the OpenAI API.
- Fewer refusals doesn't change the law or the user's own terms: don't use these models to harm people.
