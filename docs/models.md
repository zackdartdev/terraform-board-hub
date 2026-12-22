# Models

## With a provider key

Open *Modelos*, choose a provider and paste the key.

| Provider | Create a key at |
| --- | --- |
| Anthropic | [platform.claude.com](https://platform.claude.com/settings/keys) |
| OpenAI | [platform.openai.com](https://platform.openai.com/api-keys) |
| Google Gemini | [aistudio.google.com](https://aistudio.google.com/apikey) |
| OpenRouter | [openrouter.ai](https://openrouter.ai/settings/keys) |
| DeepSeek | [platform.deepseek.com](https://platform.deepseek.com/api_keys) |
| xAI | [console.x.ai](https://console.x.ai) |
| Mistral | [console.mistral.ai](https://console.mistral.ai/api-keys) |

Your plan sets how many you can have connected at once. A chat subscription, such as ChatGPT Plus or Claude Pro, is usually separate from API credit, so check your provider's billing page.

The key is encrypted and stored in a cookie that page scripts can't read. The server opens it only to call the provider. It isn't saved to your account, so connect it again on each device. Set a spending limit at the provider too.

### Saving tokens

The hub sends the agent the parts of your data that relate to the question, not all of it, and the composer shows how full the context window is. A token economy setting shortens answers without cutting numbers, deadlines or sources.

## On your own computer

<p align="center"><img alt="The local models section of the landing page, rating models by size for a chosen computer" src="images/local-models.png" width="760"></p>

Terraform Hub talks to a model server you already run:

| Server | Address | From the website |
| --- | --- | --- |
| [LM Studio](https://lmstudio.ai) | `127.0.0.1:1234` | Turn on the local server and enable CORS |
| [Ollama](https://ollama.com) | `127.0.0.1:11434` | Allow the site's address in `OLLAMA_ORIGINS` |

For LM Studio, `lms server start --cors` does both. For Ollama on Windows, run this, then quit and reopen Ollama:

```powershell
setx OLLAMA_ORIGINS "https://terraform-board-hub.vercel.app"
```

The Windows app doesn't need either CORS step.

1. Start the server and download a model there.
2. In Terraform Hub, open *Modelos* and turn on local models.
3. Pick how much of the computer it may use:

| Setting | Largest model file | Good for |
| --- | --- | --- |
| *Leve* | 4.5 GB | Keeping the computer free for other work |
| *Equilibrado* | 9 GB | 32 GB of RAM with other programs open |
| *Forte* | 20 GB | Closing everything else |

Our reference: Qwen 3.5 9B on a 32 GB laptop with Intel Arc B390 graphics used about 12 GB of memory and produced about 20 tokens per second. That is one machine. Yours will differ.

### Getting more out of a small model

A 9B model handed a big vague job will disappoint you. The hub gives it one job at a time, a short instruction and an output format enforced by schema. Dates and links between items are computed by code instead of guessed. Quick questions go to the smallest capable model, and heavier ones to the largest that fits. After about three minutes idle, the memory is released.

> LM Studio with CORS on accepts requests from **any** site open in your browser. Turn its server off when you aren't using it, or use the Windows app and leave CORS off.
