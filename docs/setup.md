# Setup notes (Ubuntu)

These notes describe the native Ubuntu + pipx setup used for this project. Software installation instructions can change, so consult the official documentation before reproducing the setup on a different machine.

## Prerequisites

- A supported Ubuntu installation.
- Several gigabytes of free disk space for the model, plus space for application data and caches.
- Internet access for installing Ollama/Open WebUI and downloading the model.

## Install Ollama

Follow [the official Ollama Linux installation instructions](https://ollama.com/download).

Verify that the command is available and download the model:

```bash
ollama --version
ollama pull llama3
ollama list
```

Test the model independently of the WebUI:

```bash
ollama run llama3
```

If the model responds in the terminal, Ollama and the model are working independently of Open WebUI.

## Install Open WebUI with pipx

Install pipx if needed:

```bash
sudo apt update
sudo apt install pipx
pipx ensurepath
```

Open a new terminal so the updated PATH is loaded, then run:

```bash
pipx install open-webui
open-webui serve
```

Keep the server terminal open while testing. The default local interface is usually `http://localhost:8080`.

Avoid installing Python applications directly into Ubuntu's system Python with `sudo pip` or an unqualified system `pip install`. Ubuntu may mark the system Python environment as externally managed; pipx keeps command-line applications in isolated environments.

## Verify each layer

1. **Model:** `ollama list` should show the downloaded model.
2. **Ollama service:** `systemctl status ollama` should show whether the service is running on installations that use the systemd service.
3. **WebUI process:** `open-webui serve` should start without a fatal error.
4. **Browser:** open `http://localhost:8080` on the same laptop.
5. **Model connection:** confirm that Open WebUI can see the Ollama model and receive a response.

For a native installation on one machine, Open WebUI normally connects to Ollama at `http://localhost:11434`. Container deployments may require a different hostname; use the official Open WebUI documentation for the selected deployment method.

## Data and backups

Open WebUI's database and configuration locations can vary with version, installation method, and environment variables. Do not assume one fixed path. Before account recovery, upgrades, or database changes:

1. Stop the Open WebUI server cleanly.
2. Locate the actual database used by that running installation.
3. Make a separate backup and verify that the backup file exists.
4. Follow the recovery guidance for the installed Open WebUI version.

Keep database files, backups, chat exports, and secret-key files outside this Git repository.
