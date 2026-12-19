# Installation

Installs Bifrost MCP on Windows and registers it with Claude Code for all projects.

## Prerequisites

- Python 3.11+
- Git
- [Gpg4win](https://gpg4win.org) (GPG + gpg-agent)
- gopass: `winget install gopass.gopass`

## 1. Set up gopass (first time only)

```powershell
gpg --quick-generate-key "Your Name <you@example.com>"   # set a passphrase
gopass setup                                             # pick the key you just created
gopass ls                                                # must succeed
```

Optional: have gpg-agent cache the passphrase longer by adding this to `%APPDATA%\gnupg\gpg-agent.conf`:

```
default-cache-ttl 86400
max-cache-ttl 86400
```

## 2. Install Bifrost

```powershell
git clone -b legacy-winrm-gopass https://github.com/filip291/bifrost-mcp.git C:\Tools\bifrost-mcp
cd C:\Tools\bifrost-mcp
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\bifrost-mcp.exe --help
```

Use an editable install (`-e`). Code changes then only need a reconnect, not a reinstall.

## 3. Register with Claude Code

```powershell
claude mcp add --scope user bifrost -- C:\Tools\bifrost-mcp\.venv\Scripts\bifrost-mcp.exe
```

In Claude Code, run `/mcp` and check that **bifrost** shows as connected.

## 4. Add credentials

See [credentials.md](credentials.md).

## Updating

```powershell
cd C:\Tools\bifrost-mcp
git pull
```

Then reconnect bifrost from `/mcp`. If `requirements.txt` changed, disable bifrost in `/mcp` first, then run `pip install -r requirements.txt`. The running server locks its `.exe`.

## Notes

- Bifrost reads a `.env` file from the folder Claude Code starts in. A `.env` that isn't `KEY=VALUE` produces harmless `python-dotenv could not parse` warnings.
