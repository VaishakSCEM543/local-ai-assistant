# Local AI Assistant

A self-hosted chat environment for running a large language model locally on Ubuntu using **Ollama**, **Llama 3**, and **Open WebUI**.

This repository documents the deployment, architecture, troubleshooting, and learning notes for the system. It is a deployment and integration project: Llama 3 is a pretrained model; this project does **not** train a model from scratch.

## Demo

![Local AI Assistant running with Llama 3 in Open WebUI](<img width="1920" height="1077" alt="Screenshot from 2026-12-25 23-32-03" src="https://github.com/user-attachments/assets/32b8eaa0-d150-4b67-932a-3b1813a406fe" />
)

## What it does

- Runs the Llama 3 model through the local Ollama runtime.
- Provides a browser-based chat interface through Open WebUI.
- Uses the local Ollama API for model inference.
- Documents the setup process and troubleshooting experience.

Internet access is needed to install software and download the model. After the model is downloaded, local inference can run without an internet connection. Optional Open WebUI features and external integrations may still use network services.

## Architecture

```text
Browser
  |
  | http://localhost:8080
  v
Open WebUI
  |
  | Ollama API (normally http://localhost:11434)
  v
Ollama runtime
  |
  v
Llama 3 model
```

- **Open WebUI** is the chat interface.
- **Ollama** manages and runs the model and provides its local API.
- **Llama 3** generates responses.

See [docs/architecture.md](docs/architecture.md) for more detail.

## Environment used for this setup

These are the versions observed on the machine during the original setup, not claims about the latest available releases.

| Component | Recorded environment |
| --- | --- |
| Operating system | Ubuntu 24.04 (Noble) |
| Python | 3.12 |
| Ollama | 0.21.2 |
| Open WebUI | 0.9.2, installed with pipx |
| Model | `llama3:latest` (approximately 4.7 GB on that machine) |

Your versions and storage requirements may differ. The model download requires several gigabytes of disk space.

## Getting started

The steps below describe the native Ubuntu installation used for this project. Check the official installation instructions for current requirements before installing.

### 1. Install Ollama and download Llama 3

Install Ollama using the instructions at [ollama.com/download](https://ollama.com/download). Then open a terminal:

```bash
ollama --version
ollama pull llama3
ollama list
```

To test the model directly in the terminal:

```bash
ollama run llama3
```

Type a prompt to test it. Enter `/bye` to leave the interactive session.

### 2. Install Open WebUI

This setup used **pipx** to install Open WebUI in an isolated Python environment. On Ubuntu, install and initialise pipx if it is not already available:

```bash
sudo apt update
sudo apt install pipx
pipx ensurepath
```

Open a new terminal after `pipx ensurepath`, then install and start Open WebUI:

```bash
pipx install open-webui
open-webui serve
```

Keep this terminal open while using the interface. Open WebUI normally serves the local interface at [http://localhost:8080](http://localhost:8080).

For current installation guidance and configuration options, refer to the [Open WebUI documentation](https://docs.openwebui.com/).

### 3. Connect Open WebUI to Ollama

When both applications run natively on the same Ubuntu machine, the Ollama API is normally available at:

```text
http://localhost:11434
```

Check the connection in Open WebUI's model/connection settings if the model is not listed. If you use a container-based installation instead, the correct Ollama address may be different; follow the Open WebUI documentation for that deployment type.

## Security and privacy

- Keep the Ollama API bound to localhost unless you have a specific, protected network setup. Do not expose an unauthenticated Ollama API directly to the public internet.
- If accessing Open WebUI from another device, expose only the WebUI service to a trusted network, configure authentication, and use appropriate firewall rules.
- Local model inference does not mean every feature is offline. External tools, integrations, sign-in providers, and optional features may contact external services.
- Never commit passwords, password hashes, API keys, session secrets, `.webui_secret_key`, database files, chat exports, or model weights.
- Back up the Open WebUI database before attempting account or database recovery.

## Repository contents

- `docs/architecture.md` — components and request flow.
- `docs/setup.md` — setup notes and verification steps.
- `docs/troubleshooting.md` — issues encountered and safe checks.
- `docs/learning-log.md` — concepts learned and future improvements.
- `.gitignore` — excludes local data and sensitive files from Git.

## Current scope and future work

The current milestone is a working local chat setup using an existing pretrained model. Possible improvements include:

- Build a small Python client that calls the Ollama API.
- Record CPU, RAM, and (if available) GPU usage while generating responses.
- Add a repeatable configuration check.
- Explore retrieval-augmented generation (RAG) over a small collection of non-sensitive documents.
- Add a carefully permissioned tool or API integration.

A feature should be tested before being described as complete.

## Learning outcomes

This project provides practical experience with Linux services, local APIs, Python environments, model runtimes, client-server architecture, authentication, and troubleshooting.

## References

- [Ollama](https://ollama.com/)
- [Ollama documentation](https://docs.ollama.com/)
- [Open WebUI source repository](https://github.com/open-webui/open-webui)
- [Open WebUI documentation](https://docs.openwebui.com/)
- [pipx documentation](https://pipx.pypa.io/stable/)

---

**Project status:** Initial local deployment documented. Further experiments and improvements will be added as they are implemented and verified.
