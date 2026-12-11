# Blitzed AI

A local-first AI chat interface for LM Studio.

## Run it

1. Install and open [LM Studio](https://lmstudio.ai/).
2. Download and load a chat model.
3. Start the local server from LM Studio's **Developer** / **Local Server** section. The default address is `http://127.0.0.1:1234`.
4. Open Blitzed AI in a browser on the same computer as LM Studio.

The browser connects directly to LM Studio's OpenAI-compatible API. No OpenAI API key is required.

## GitHub Pages

Open **Settings → Pages** in this repository. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then save.

The site URL is:

https://walkersky31415.github.io/Blitzed-AI/

## LM Studio connection / CORS

If the website cannot connect, make sure the LM Studio server is running and its CORS settings allow this exact origin:

`https://walkersky31415.github.io`

Do not publish an LM Studio API key in this repository. Keep authentication disabled for this local-only setup, or use a private authenticated proxy if you later expose the server beyond your own computer.

## Current features

- Detects chat models exposed by LM Studio
- Streaming chat responses
- Browser-local conversation history
- Basic text/code file attachments (up to 500 KB)

Chats are stored in the current browser's local storage. They are not synced between devices.

## Important limitation

GitHub Pages hosts the static website. The LM Studio server remains on your Mac, so this version is designed to work from a browser on that same Mac. Other people or devices cannot use your local model just by opening the public Pages URL.
