# Architecture

## Component overview

| Component | Responsibility | Typical local endpoint |
| --- | --- | --- |
| Browser | Displays the chat interface and sends user prompts | `http://localhost:8080` |
| Open WebUI | Web application, user interface, chat/session handling | Port `8080` by default |
| Ollama | Loads the model and exposes an API for inference | `http://localhost:11434` by default |
| Llama 3 | Pretrained language model that generates output tokens | Managed by Ollama; no separate web port |

## Request flow

1. The user enters a prompt in the browser.
2. The browser sends the request to the Open WebUI server.
3. Open WebUI forwards the model request to the configured Ollama API endpoint.
4. Ollama runs inference using the selected Llama 3 model.
5. Ollama returns generated text to Open WebUI, which displays it in the browser.

## Local does not always mean offline

When Open WebUI is configured to use the Ollama instance on the same machine, the model inference request is handled locally. Installing/updating applications and downloading models require internet access. Optional integrations, external tools, authentication providers, and other features may also communicate with external services.

## Network and security boundary

For a single-laptop setup, prefer keeping Ollama reachable only through loopback (`127.0.0.1`). Do not expose the unauthenticated Ollama API to the public internet. If another device on a trusted home network needs to access the chat UI, configure and protect the WebUI endpoint separately; avoid making the Ollama API publicly reachable.
