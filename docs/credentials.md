# Credentials

Passwords live in gopass and are never passed to or shown to the agent. Bifrost looks up the credential by **slug**, built from the protocol, user and host.

## Slug format

| Purpose | Slug | Notes |
|---|---|---|
| WinRM | `winrm://DOMAIN\user@host` | Domain-style usernames only (`DOMAIN\user`, not `user@domain`) |
| SSH | `ssh://user@host` | Add `:port` if not 22, e.g. `ssh://user@host:2222` |
| sudo | `sudo://user@host` | Used to warm sudo after SSH login |

`host` must match exactly what you connect to, either the IP or the hostname.

**Servers outside the domain (local accounts):** use the server's computer name as the domain, e.g. `winrm://WEBSRV01\Administrator@10.0.0.30`. The built-in `Administrator` works as is. Other local admin accounts are refused over WinRM unless the server has `LocalAccountTokenFilterPolicy = 1` set.

## Add

```powershell
$b = "C:\Tools\bifrost-mcp\.venv\Scripts\bifrost-mcp.exe"

& $b credential add 'winrm://CONTOSO\jdoe@10.0.0.15' --password     # prompts for the password
& $b credential add 'ssh://jdoe@10.0.0.20' --password                # also offers to store a sudo password
& $b credential add 'ssh://jdoe@10.0.0.20' --key C:\Users\jdoe\.ssh\id_ed25519
```

Use single quotes around WinRM slugs so PowerShell leaves the `\` alone.

## List / check

```powershell
& $b credential list
& $b credential list --host 10.0.0.15
& $b credential show 'winrm://CONTOSO\jdoe@10.0.0.15'
```

## Change a password

`add` won't overwrite an existing record, so remove it first:

```powershell
& $b credential remove 'winrm://CONTOSO\jdoe@10.0.0.15' --password
& $b credential add    'winrm://CONTOSO\jdoe@10.0.0.15' --password
```

## Default account (optional)

Used when you connect without naming a user, or when the agent sets `use_default_credential`:

```powershell
& $b credential set-default    # interactive: username, password, SSH key
```

## Unlock

After a reboot, or once the gpg-agent cache expires, unlock once so the agent caches your GPG passphrase:

```powershell
& $b credential unlock                              # picks any credential
& $b credential unlock --host 10.0.0.15 --purpose winrm
```

If a connection fails with a decryption error, run this and retry.
