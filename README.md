# Blitzed AI

A local-first AI chat interface for LM Studio, with optional account-based conversation sync.

## Run it

1. Install and open [LM Studio](https://lmstudio.ai/).
2. Download and load a chat model.
3. Start the local server from LM Studio's **Developer** / **Local Server** section.
4. Open Blitzed AI in a browser on the same computer or network as the LM Studio host, using the configured local server address.

The browser connects directly to LM Studio's OpenAI-compatible API. No hosted model API key is required.

## Accounts and conversation sync

Blitzed AI supports sign-in using a Blitzed Arcade account. Signed-in conversations are synced to the Blitzed AI Supabase project and protected by row-level security so each account can access only its own conversations.

The browser also keeps a local copy of chat history. Cloud sync requires an internet connection and a valid account session; local model inference still runs on the LM Studio machine.

## GitHub Pages

Open **Settings → Pages** in this repository. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.

The site URL is:

https://walkersky31415.github.io/Blitzed-AI/

## LM Studio connection / network access

- Keep LM Studio running on the computer that hosts the model.
- Configure the app's local API address to match that machine's reachable LAN address and port.
- Allow the GitHub Pages origin in LM Studio's CORS settings if the browser blocks requests.
- Do not expose the LM Studio server directly to the public internet. Use a properly authenticated private gateway if remote access is ever needed.
- Never publish private API keys or Supabase service-role keys in this repository. The browser should use only a publishable Supabase key.

## Current features

- Detects chat models exposed by the configured LM Studio server.
- Streams chat responses from the local model.
- Keeps browser-local conversation history and syncs signed-in conversations to Supabase.
- Supports basic text/code file attachments (up to 500 KB).

## Architecture and limitations

GitHub Pages hosts the static website. Model inference remains on your LM Studio computer; Supabase provides account and cloud-data services, not model hosting or extra inference speed. Opening the public Pages URL on another device does not make that device able to use a model running on your Mac unless it can securely reach the LM Studio host.
