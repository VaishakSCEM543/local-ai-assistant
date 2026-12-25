# Learning log

This file records what was learned while bringing up the local assistant. Add dated entries as the project evolves; distinguish verified results from ideas that have not been tested yet.

## Initial deployment

- Installed Ollama on Ubuntu and downloaded the pretrained `llama3:latest` model.
- Installed Open WebUI using pipx, keeping it separate from Ubuntu's system Python environment.
- Started Open WebUI with `open-webui serve` and accessed it from a browser at `http://localhost:8080`.
- Confirmed that prompts could be sent to the local Llama 3 model and responses appeared in the chat UI.
- Identified the roles of the browser, WebUI server, Ollama API, and model runtime.

## Troubleshooting lessons

- A working browser page does not by itself prove that model connectivity or account authentication is working; check each layer separately.
- Open WebUI account information is stored in its database. Locate the database used by the active installation rather than assuming a default directory.
- Back up the database before any recovery or schema-level work.
- Treat password hashes, secret keys, database files, and chat history as private data. Never commit them to a public repository.
- Ubuntu's externally-managed Python environment is a reason to use an isolated tool such as pipx rather than forcing packages into system Python.

## Future experiments (not yet implemented)

- Build a small Python command-line client for the Ollama API.
- Compare response latency and resource usage for different model settings.
- Add a repeatable health-check script for Ollama and Open WebUI.
- Try retrieval-augmented generation (RAG) using a small set of non-sensitive documents.
- Document secure access from a second device on a trusted local network.

Update this file only after an experiment has actually been performed. Record the hardware, software versions, commands, observations, and any limitations.
