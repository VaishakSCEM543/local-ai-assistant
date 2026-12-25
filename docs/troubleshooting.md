# Troubleshooting notes

These are safe first checks for the native Ubuntu setup. Read the output before changing configuration. Avoid deleting application data as a first troubleshooting step.

## The model does not appear in Open WebUI

Check that the model exists in Ollama:

```bash
ollama list
```

If it is absent, download it:

```bash
ollama pull llama3
```

Test it directly:

```bash
ollama run llama3
```

If it works in the terminal but not in Open WebUI, check the Ollama connection URL in Open WebUI. For a native same-machine setup, it is normally `http://localhost:11434`.

## Ollama is not running

On systems where Ollama is installed as a systemd service, inspect its status:

```bash
systemctl status ollama
```

Do not change the service's network binding unless you understand which devices should be able to reach it. Prefer localhost-only access for a single-laptop setup.

## Open WebUI does not open in the browser

- Confirm that `open-webui serve` is still running in its terminal.
- Try `http://localhost:8080` on the same laptop.
- Read the server terminal for startup errors.
- Check whether another application is already using port 8080 before changing ports.

## Login or account-recovery issue

- Do not assume that a missing sign-up button means the database is damaged.
- Do not delete `webui.db`, the Open WebUI data directory, or the pipx environment to fix a login error.
- Stop Open WebUI before inspecting or backing up its database.
- Locate the database used by the active installation; paths vary by version and setup.
- Make and verify a backup before any database change.
- Use the official recovery instructions for the installed Open WebUI version. Database schemas and recovery methods can change between releases.

## SQLite command is unavailable

The `sqlite3` command-line program is optional. Do not install it unless you need to inspect a SQLite database. Python packages may also provide SQLite access, but use read-only inspection where possible.

## Important security reminder

Do not expose an unauthenticated Ollama API to the internet. A WebUI login page does not automatically protect the Ollama API on a separate network interface.
