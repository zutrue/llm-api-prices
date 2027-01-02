# LLM API prices

Live API prices for 128 AI models, from Claude, GPT and Gemini to DeepSeek, Qwen, Nano Banana and Seedance, with each lab's list price beside the price on [Zurelay](https://zurelay.com). Updated every day, as JSON and CSV, with a dated snapshot so the history builds up.

Last updated: **2027-01-02**

- [`data/prices.json`](data/prices.json): every model, with `price`, `reference_price` and `saving_percent`
- [`data/prices.csv`](data/prices.csv): the same, one row per model, for spreadsheets
- [`data/history/`](data/history): one snapshot per day
- Live, without this repo: <https://zurelay.com/prices.json> and <https://zurelay.com/prices.csv>

## Chat models

Per 1M input / output tokens, cheapest output first. List price is the lab's own.

| Model | Lab | List price | Zurelay | Saving |
| --- | --- | --- | --- | --- |
| [Ministral 3 3B](https://zurelay.com/models/ministral-3-3b) | Mistral AI | $0.10 / $0.10 | $0.03 / $0.03 | 70% |
| [Ministral 3 14B](https://zurelay.com/models/ministral-3-14b) | Mistral AI | $0.20 / $0.20 | $0.06 / $0.06 | 70% |
| [Hy4 Flash](https://zurelay.com/models/hy4-flash) | Tencent | $0.07 / $0.281 | $0.015 / $0.062 | 78% |
| [DeepSeek V4 Flash 0731](https://zurelay.com/models/deepseek-v4-flash-0731) | DeepSeek | $0.14 / $0.28 | $0.029 / $0.087 | 69% |
| [DeepSeek V4.1 Flash 1214](https://zurelay.com/models/deepseek-v4.1-flash-1214) | DeepSeek | $0.30 / $1.20 | $0.03 / $0.12 | 90% |
| [DeepSeek V4.1 Flash 1017](https://zurelay.com/models/deepseek-v4.1-flash-1017) | DeepSeek | $0.30 / $1.20 | $0.03 / $0.12 | 90% |
| [DeepSeek V4.1 Flash](https://zurelay.com/models/deepseek-v4.1-flash) | DeepSeek | $0.30 / $1.20 | $0.03 / $0.12 | 90% |
| [DeepSeek V4 Flash](https://zurelay.com/models/deepseek-v4-flash) | DeepSeek | $0.30 / $1.20 | $0.03 / $0.12 | 90% |
| [GPT-6 Luna](https://zurelay.com/models/gpt-6-luna) | OpenAI | $0.10 / $0.50 | $0.025 / $0.125 | 75% |
| [MiMo V2.6 Flash](https://zurelay.com/models/mimo-v2.6-flash) | Xiaomi | $0.14 / $0.28 | $0.075 / $0.15 | 46% |
| [GLM-5.3 Flash](https://zurelay.com/models/glm-5.3-flash) | Z.ai | $0.15 / $0.50 | $0.058 / $0.19 | 62% |
| [Claude Haiku 5.5](https://zurelay.com/models/claude-haiku-5-5) | Anthropic | $0.10 / $0.50 | $0.04 / $0.20 | 60% |
| [Qwen 3.8 Flash](https://zurelay.com/models/qwen3.8-flash) | Alibaba | $0.15 / $0.47 | $0.07 / $0.22 | 53% |
| [MiniMax M3.1 Flash](https://zurelay.com/models/minimax-m3.1-flash) | MiniMax | $0.15 / $0.60 | $0.06 / $0.24 | 60% |
| [Muse Ember 1.1](https://zurelay.com/models/muse-ember-1.1) | Meta | $0.07 / $0.35 | $0.049 / $0.245 | 30% |
| [DeepSeek V4.1 Flash 1214 Abliterated](https://zurelay.com/models/deepseek-v4.1-flash-1214-abliterated) | DeepSeek | $0.075 / $0.30 | $0.07 / $0.28 | 7% |
| [GLM-4.7 Flash Heretic](https://zurelay.com/models/glm-4.7-flash-heretic) | Z.ai | $0.07 / $0.40 | $0.061 / $0.35 | 13% |
| [MiniMax M2.5](https://zurelay.com/models/minimax-m2.5) | MiniMax | $0.30 / $1.20 | $0.10 / $0.39 | 68% |
| [GPT-5.6 Luna](https://zurelay.com/models/gpt-5.6-luna) | OpenAI | $0.20 / $1.20 | $0.079 / $0.47 | 61% |
| [Qwen 3.8 Omni Flash](https://zurelay.com/models/qwen3.8-omni-flash) | Alibaba | $0.15 / $0.47 | $0.15 / $0.47 | 0% |
| [MiniMax M3](https://zurelay.com/models/minimax-m3) | MiniMax | $0.30 / $1.20 | $0.13 / $0.51 | 57% |
| [MiMo V2.6 Pro](https://zurelay.com/models/mimo-v2.6-pro) | Xiaomi | $0.435 / $0.87 | $0.28 / $0.56 | 36% |
| [Gemini 3.1 Flash-Lite](https://zurelay.com/models/gemini-3.1-flash-lite) | Google | $0.25 / $1.50 | $0.10 / $0.59 | 61% |
| [DeepSeek V4.1 Flash 1017 Uncensored](https://zurelay.com/models/deepseek-v4.1-flash-1017-uncensored) | DeepSeek | $0.165 / $0.66 | $0.15 / $0.60 | 9% |
| [DeepSeek V4 Pro 0813](https://zurelay.com/models/deepseek-v4-pro-0813) | DeepSeek | $1.32 / $3.96 | $0.23 / $0.62 | 84% |
| [Step 5 Preview](https://zurelay.com/models/step-5-preview) | StepFun | $1.00 / $2.70 | $0.25 / $0.68 | 75% |
| [Kimi K3.2 Flash](https://zurelay.com/models/kimi-k3.2-flash) | Moonshot AI | $0.30 / $1.20 | $0.21 / $0.84 | 30% |
| [Gemma 4 Uncensored](https://zurelay.com/models/gemma-4-uncensored) | Google | $0.19 / $0.88 | $0.20 / $0.93 | 0% |
| [Kimi K2.5](https://zurelay.com/models/kimi-k2.5) | Moonshot AI | $0.60 / $3.00 | $0.20 / $0.95 | 68% |
| [Gemini 3.5 Flash-Lite](https://zurelay.com/models/gemini-3.5-flash-lite) | Google | $0.30 / $2.50 | $0.12 / $1.04 | 58% |
| [Gemini 3.8 Flash](https://zurelay.com/models/gemini-3.8-flash) | Google | $0.75 / $3.75 | $0.22 / $1.10 | 71% |
| [GLM-5.4](https://zurelay.com/models/glm-5.4) | Z.ai | $1.19 / $4.29 | $0.30 / $1.15 | 73% |
| [GLM-5.3](https://zurelay.com/models/glm-5.3) | Z.ai | $1.40 / $4.40 | $0.165 / $1.15 | 74% |
| [Abliterated Large Flash v2](https://zurelay.com/models/abliterated-large-flash-v2) | Abliteration AI | $1.00 / $2.00 | $0.60 / $1.20 | 40% |
| [GLM-5.2](https://zurelay.com/models/glm-5.2) | Z.ai | $1.40 / $4.40 | $0.38 / $1.21 | 73% |
| [GPT-6.1 Terra](https://zurelay.com/models/gpt-6.1-terra) | OpenAI | $1.00 / $5.00 | $0.25 / $1.25 | 75% |
| [Kimi K2.6](https://zurelay.com/models/kimi-k2.6) | Moonshot AI | $0.95 / $4.00 | $0.30 / $1.30 | 68% |
| [Gemini 3.7 Flash](https://zurelay.com/models/gemini-3.7-flash) | Google | $0.75 / $3.75 | $0.32 / $1.59 | 58% |
| [Qwen4 Max](https://zurelay.com/models/qwen4-max) | Alibaba | $1.50 / $4.50 | $0.60 / $1.80 | 60% |
| [MiniMax M4](https://zurelay.com/models/minimax-m4) | MiniMax | $0.80 / $3.10 | $0.50 / $1.95 | 37% |
| [Step 5](https://zurelay.com/models/step-5) | StepFun | $1.00 / $2.70 | $0.72 / $1.95 | 28% |
| [Grok 4.7](https://zurelay.com/models/grok-4.7) | xAI | $2.00 / $6.00 | $0.70 / $2.10 | 65% |
| [GPT-6.2 Sol](https://zurelay.com/models/gpt-6.2-sol) | OpenAI | $2.00 / $10.00 | $0.50 / $2.50 | 75% |
| [GPT-6.1 Sol](https://zurelay.com/models/gpt-6.1-sol) | OpenAI | $2.00 / $10.00 | $0.50 / $2.50 | 75% |
| [GPT-6 Sol](https://zurelay.com/models/gpt-6-sol) | OpenAI | $2.00 / $10.00 | $0.50 / $2.50 | 75% |
| [Claude Haiku 4.5](https://zurelay.com/models/claude-haiku-4-5) | Anthropic | $1.00 / $5.00 | $0.54 / $2.70 | 46% |
| [Gemini Helium](https://zurelay.com/models/gemini-helium) | Google | $1.50 / $7.50 | $0.60 / $3.00 | 60% |
| [Gemini 4 Hydrogen](https://zurelay.com/models/gemini-4-hydrogen) | Google | $1.50 / $7.50 | $0.60 / $3.00 | 60% |
| [GPT-5.6 Terra](https://zurelay.com/models/gpt-5.6-terra) | OpenAI | $2.00 / $12.00 | $0.54 / $3.26 | 73% |
| [Gemini 3.1 Pro](https://zurelay.com/models/gemini-3.1-pro) | Google | $2.00 / $12.00 | $0.50 / $3.45 | 71% |
| [Qwen 3.8 Max](https://zurelay.com/models/qwen3.8-max) | Alibaba | $2.00 / $6.00 | $1.20 / $3.60 | 40% |
| [Claude Sonnet 5.6](https://zurelay.com/models/claude-sonnet-5-6) | Anthropic | $2.00 / $10.00 | $0.79 / $3.95 | 61% |
| [Claude Sonnet 5.5](https://zurelay.com/models/claude-sonnet-5-5) | Anthropic | $2.00 / $10.00 | $0.79 / $3.95 | 61% |
| [Arlen](https://zurelay.com/models/arlen-1) | Abliteration AI | $3.00 / $10.00 | $1.19 / $3.97 | 60% |
| [Kimi K3.1 Pro](https://zurelay.com/models/kimi-k3.1-pro) | Moonshot AI | $2.00 / $10.00 | $0.80 / $4.00 | 60% |
| [Abliterated Large V2](https://zurelay.com/models/abliterated-large-v2) | Abliteration AI | $3.00 / $5.00 | $2.93 / $4.88 | 2% |
| [GPT-5.6 Sol](https://zurelay.com/models/gpt-5.6-sol) | OpenAI | $4.00 / $20.00 | $1.14 / $5.70 | 72% |
| [Gemini 4 Neon](https://zurelay.com/models/gemini-4-neon) | Google | $3.00 / $15.00 | $1.20 / $6.00 | 60% |
| [Kimi K3](https://zurelay.com/models/kimi-k3) | Moonshot AI | $3.00 / $15.00 | $1.27 / $6.37 | 58% |
| [Claude Opus 5.6](https://zurelay.com/models/claude-opus-5-6) | Anthropic | $4.00 / $20.00 | $1.60 / $8.00 | 60% |
| [Claude Opus 5.5](https://zurelay.com/models/claude-opus-5-5) | Anthropic | $4.00 / $20.00 | $1.60 / $8.00 | 60% |
| [Gemini 4 Carbon](https://zurelay.com/models/gemini-4-carbon) | Google | $4.00 / $20.00 | $1.60 / $8.00 | 60% |
| [Claude Opus 5](https://zurelay.com/models/claude-opus-5) | Anthropic | $5.00 / $25.00 | $1.75 / $8.75 | 65% |
| [Claude Opus 4.7](https://zurelay.com/models/claude-opus-4-7) | Anthropic | $5.00 / $25.00 | $1.78 / $8.93 | 64% |
| [GPT-6.3 Astra](https://zurelay.com/models/gpt-6.3-astra) | OpenAI | $8.00 / $40.00 | $2.00 / $10.00 | 75% |
| [GPT-6.2 Astra](https://zurelay.com/models/gpt-6.2-astra) | OpenAI | $8.00 / $40.00 | $2.00 / $10.00 | 75% |
| [Claude Opus 4.8](https://zurelay.com/models/claude-opus-4-8) | Anthropic | $5.00 / $25.00 | $2.40 / $12.00 | 52% |
| [Claude Opus 4.6](https://zurelay.com/models/claude-opus-4-6) | Anthropic | $5.00 / $25.00 | $2.40 / $12.00 | 52% |
| [GPT-6 Astra](https://zurelay.com/models/gpt-6-astra) | OpenAI | $10.00 / $50.00 | $2.50 / $12.50 | 75% |
| [Claude Fable 5.2](https://zurelay.com/models/claude-fable-5-2) | Anthropic | $8.00 / $40.00 | $3.20 / $16.00 | 60% |
| [Claude Fable 5](https://zurelay.com/models/claude-fable-5) | Anthropic | $10.00 / $50.00 | $3.50 / $17.50 | 65% |
| [Claude Fable 5.1](https://zurelay.com/models/claude-fable-5-1) | Anthropic | $10.00 / $50.00 | $3.60 / $18.00 | 64% |
| [Kimi K3.1 Pro Highspeed](https://zurelay.com/models/kimi-k3.1-pro-highspeed) | Moonshot AI | $4.00 / $20.00 | $3.60 / $18.60 | 7% |

## Image models

Per image, at the smallest size each model makes.

| Model | Lab | List price | Zurelay | Saving |
| --- | --- | --- | --- | --- |
| [Nano Banana 3](https://zurelay.com/models/nano-banana-3) | Google | $0.0336 | $0.025 | 26% |
| [Nano Banana 2.1](https://zurelay.com/models/nano-banana-2.1) | Google | $0.0336 | $0.03 | 11% |
| [Nano Banana Pro](https://zurelay.com/models/nano-banana-pro) | Google | $0.134 | $0.035 | 74% |
| [Nano Banana 2](https://zurelay.com/models/nano-banana-2) | Google | $0.067 | $0.025 | 63% |
| [Nano Banana 2 Lite](https://zurelay.com/models/nano-banana-2-lite) | Google | $0.0336 | $0.016 | 52% |
| [GPT Image 2.6 Flare](https://zurelay.com/models/gpt-image-2.6-flare) | OpenAI | $0.053 | $0.008 | 85% |
| [GPT Image 2.6 Sunburst](https://zurelay.com/models/gpt-image-2.6-sunburst) | OpenAI | $0.053 | $0.008 | 85% |
| [GPT Image 2.5 Flare](https://zurelay.com/models/gpt-image-2.5-flare) | OpenAI | $0.0527 | $0.008 | 85% |
| [GPT Image 2.5 Sunburst](https://zurelay.com/models/gpt-image-2.5-sunburst) | OpenAI | $0.0527 | $0.008 | 85% |
| [GPT Image 2](https://zurelay.com/models/gpt-image-2) | OpenAI | $0.053 | $0.02 | 62% |
| [Grok Imagine Image 2.0](https://zurelay.com/models/grok-imagine-image-2.0) | xAI | $0.06 | $0.045 | 25% |
| [FLUX 3 Image](https://zurelay.com/models/flux-3-image) | Black Forest Labs | $0.048 | $0.04 | 17% |
| [Muse Image 2](https://zurelay.com/models/muse-image-2) | Meta | $0.01 | $0.009 | 10% |
| [Seedream 5.5](https://zurelay.com/models/seedream-5.5) | ByteDance | $0.02 | $0.0175 | 12% |
| [Wan 2.7 Image](https://zurelay.com/models/wan-2.7-image) | Alibaba | $0.03 | $0.026 | 13% |
| [Wan 2.7 Image Pro](https://zurelay.com/models/wan-2.7-image-pro) | Alibaba | $0.075 | $0.065 | 13% |
| [Ideogram 4](https://zurelay.com/models/ideogram-4) | Ideogram | $0.06 | $0.054 | 10% |
| [Krea 2 Large](https://zurelay.com/models/krea-2-large) | Krea | $0.06 | $0.055 | 8% |

## Video models

Per second of video. The comparison is fal.ai's price, or the lab's own where it sells video.

| Model | Lab | Compared with | Zurelay | Saving |
| --- | --- | --- | --- | --- |
| [Seedance 2.5 Flash](https://zurelay.com/models/seedance-2.5-flash) | ByteDance | — | from $0.097/s | — |
| [Seedance 2.5](https://zurelay.com/models/seedance-2.5) | ByteDance | $0.215/s at 480p (fal.ai) | from $0.135/s | 37% |
| [Seedance 2.0](https://zurelay.com/models/seedance-2.0) | ByteDance | $0.141/s at 480p (fal.ai) | from $0.097/s | 31% |
| [Muse Video 2](https://zurelay.com/models/muse-video-2) | Meta | $0.08/s at 720p (Meta) | from $0.05/s | 38% |
| [Kling 4.5 Preview](https://zurelay.com/models/kling-4.5-preview) | Kuaishou | — | from $0.06/s | — |
| [Seedance 2.0 Fast](https://zurelay.com/models/seedance-2.0-fast) | ByteDance | $0.113/s at 480p (fal.ai) | from $0.074/s | 34% |
| [Gemini Omni 1.2 Flash](https://zurelay.com/models/gemini-omni-1.2-flash) | Google | $0.07/s at 720p (Google) | from $0.042/s | 40% |
| [Kling 4.0](https://zurelay.com/models/kling-4.0) | Kuaishou | $0.157/s at 720p (Kling) | from $0.157/s | — |
| [Seedance 2.0 Mini](https://zurelay.com/models/seedance-2.0-mini) | ByteDance | $0.0703/s at 480p (fal.ai) | from $0.047/s | 33% |
| [Kling 4.0 Flash](https://zurelay.com/models/kling-4.0-flash) | Kuaishou | $0.094/s at 720p (Kling) | from $0.094/s | — |
| [Kling 3.0](https://zurelay.com/models/kling-3.0) | Kuaishou | — | from $0.125/s | — |
| [Wan 3.0](https://zurelay.com/models/wan-3.0) | Alibaba | — | from $0.039/s | — |
| [Wan 3.0 Prime](https://zurelay.com/models/wan-3.0-prime) | Alibaba | $0.068/s at 480p (Alibaba) | from $0.068/s | — |
| [Vidu Q4 Preview](https://zurelay.com/models/vidu-q4-preview) | ShengShu | $0.045/s at 540p (Vidu) | from $0.045/s | — |
| [Grok Imagine Video 1.5](https://zurelay.com/models/grok-imagine-video-1.5) | xAI | $0.08/s at 480p (xAI) | from $0.071/s | 11% |
| [Veo 3.1 Fast](https://zurelay.com/models/veo-3.1-fast) | Google | $0.10/s at 720p (Google) | from $0.03/s | 70% |
| [HappyHorse 1.1](https://zurelay.com/models/happyhorse-1.1) | Alibaba | $0.07/s at 480p (Alibaba) | from $0.059/s | 16% |
| [Vidu Q3 Turbo](https://zurelay.com/models/vidu-q3-turbo) | ShengShu | $0.035/s at 540p (Vidu) | from $0.034/s | 3% |
| [PixVerse V6](https://zurelay.com/models/pixverse-v6) | PixVerse | $0.035/s at 360p (PixVerse) | from $0.024/s | 6% |
| [HappyWan](https://zurelay.com/models/happywan) | Alibaba | $0.05/s at 480p (Alibaba) | from $0.05/s | — |
| [MiniMax H3](https://zurelay.com/models/minimax-h3) | MiniMax | $0.08/s at 768p (MiniMax) | from $0.039/s | 51% |
| [HappyWan Prime](https://zurelay.com/models/happywan-prime) | Alibaba | $0.068/s at 480p (Alibaba) | from $0.064/s | 6% |
| [MAGI-2](https://zurelay.com/models/magi-2) | Sand AI | — | from $0.10/s | — |

## Fields

- `price` / `reference_price`: chat and speech per 1M tokens (`input_per_1m`, `output_per_1m`, `cached_input_per_1m`); images `per_image` and `per_image_by_size`; video `per_second_from` and `per_second_by_resolution`.
- `compared_with`: `list` for the lab's list price, or for video the provider whose price is the comparison.
- `saving_percent`: how far below the comparison Zurelay's price is (output tokens for chat, the smallest size for images).

Tools: an [LLM API cost calculator](https://zurelay.com/llm-cost-calculator) prices a month of any workload on every model, and [the cheapest LLM APIs](https://zurelay.com/cheapest-llm-api) ranks them.

## License

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it, share it and build on it, with credit to Zurelay and a link to <https://zurelay.com/models>. Code in `scripts/`: MIT.
