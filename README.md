# XENO AI

A private, browser-based AI assistant built from the Pocket AI project by [Kansop](https://github.com/Kansop/pocket-ai), used with permission.

XENO AI runs open language models directly in a compatible browser using [WebLLM](https://github.com/mlc-ai/web-llm) and WebGPU. No separate application server or model API key is required for local chat.

## Features

- ChatGPT-style conversations with streaming replies, stop, retry, edit/resend, copy, and read-aloud controls.
- On-device open models, including Qwen, Llama, and SmolLM options.
- Model download progress, local caching, and offline use after model setup.
- Local chat history with search, rename, delete, import, and export.
- Markdown rendering and syntax-highlighted code.
- Built-in personas and custom system prompts.
- Optional web search, with sources shown in chat.
- Local memory controls for saved facts and user preferences.
- Home dashboard, quick prompts, clock, recent chats, and storage information.
- Theme, accent, wallpaper, assistant name, avatar, and layout customization.
- Installable Progressive Web App (PWA).

## Run XENO AI

The app is a static website. Enable GitHub Pages for this repository using the `main` branch and the `/(root)` folder. Once Pages finishes publishing, the site will be available at:

https://lucashananigans.github.io/xeno-ai/

## Notes

- Local model inference requires a browser/device with WebGPU support and enough available memory.
- Downloaded models can be large and are stored by the browser on the device.
- Chat history, settings, and memories are stored locally in the browser.
- Web search requires an internet connection; local model chat can work offline after the model is downloaded.
- XENO AI is a personal project based on Pocket AI. Original project credit: [Kansop/pocket-ai](https://github.com/Kansop/pocket-ai).
