# OPKSSH for infrastructure operators

Bacchus regular members can use their Google Workspace account to sign in through Auth0. Use your own computer for the browser login and keep the generated private key there.

| Destination | SSH account | Privileges |
| --- | --- | --- |
| CloudStack KVM hosts | `bacchus` | Use `sudo` with the host's operator password. |
| Proxmox VE hosts `fizz`, `gin` and `ramos` | `root` | The SSH session starts with administrative privileges. |

These instructions cover the hosts that run the infrastructure. For a VM provisioned through SNUCSE Cloud, use the SSH instructions in the CloudStack UI.

## Prerequisites

1. Install OpenSSH and [OPKSSH v0.20.0](https://github.com/openpubkey/opkssh/releases/tag/v0.20.0) for your operating system and CPU architecture. Put `opkssh` on your `PATH` and run `opkssh --version`.
2. Set up your personal SNUCSE account for the `martini` jump host. Run `ssh -G martini` and check the destination and username. This command displays the configuration without opening a connection.

## Configure the provider

Save this YAML in `~/.ssh/bacchus-opkssh.yml` or `$HOME\.ssh\bacchus-opkssh.yml` on Windows. Keep the final slash in the issuer. It is part of the signed Auth0 issuer value.

```yaml
default_provider: bacchus
providers:
  - alias: bacchus
    issuer: https://dev-1p1l3bz6kxwkga5k.us.auth0.com/
    client_id: wJSxEaUpPme4QmIlpcDQgqohzpX0ErbG
    scopes: openid email profile offline_access
    redirect_uris:
      - http://localhost:3000/login-callback
      - http://localhost:10001/login-callback
      - http://localhost:11110/login-callback
```

## Sign in and keep the certificate current

Run the command below in a terminal on your computer. Choose your Bacchus Google Workspace account in the browser. Auth0 may ask for consent to offline access. OPKSSH uses this permission to renew your certificate while the command is running. Leave this terminal open and use another terminal for SSH.

### Linux and macOS

```bash
opkssh login bacchus --auto-refresh --config-path "$HOME/.ssh/bacchus-opkssh.yml" -i "$HOME/.ssh/id_bacchus"
```

### Windows PowerShell

```powershell
opkssh login bacchus --auto-refresh --config-path "$HOME\.ssh\bacchus-opkssh.yml" -i "$HOME\.ssh\id_bacchus"
```

### Renewal and membership

- Each ID token lasts one hour. The client requests a replacement about one minute before expiry. Auth0 rotates the refresh token after each successful exchange. Sign in again after at most seven days.
- Auth0 checks the Workspace account and regular membership at sign-in and on each renewal. A suspended account, a missing membership or an unavailable directory prevents renewal. A previously issued certificate can still authorize new connections until its current token expires. Existing SSH connections can remain open longer.
- If the process exits, the computer sleeps through renewal or the exchange fails, run the login command again. For a single session without automatic renewal, omit `--auto-refresh`.

## Connect through martini

Add these entries to your OpenSSH client configuration in `~/.ssh/config`, before any matching wildcard entries. Keep your personal key settings for `martini` separate. The examples use `joker` for CloudStack and the three Proxmox hosts. To add another CloudStack host, copy the `cs-joker` entry, change the alias and hostname, and include the new alias in the shared block.

```sshconfig
Host cs-joker
    HostName joker.snucse.org
    User bacchus

Host pve-fizz
    HostName fizz.snucse.org

Host pve-gin
    HostName gin.snucse.org

Host pve-ramos
    HostName ramos.snucse.org

Host pve-fizz pve-gin pve-ramos
    User root

Host cs-joker pve-fizz pve-gin pve-ramos
    ProxyJump martini
    IdentityFile ~/.ssh/id_bacchus
    CertificateFile ~/.ssh/id_bacchus-cert.pub
    IdentitiesOnly yes
    ForwardAgent no
```

On Linux and macOS, append this block to the same file to reuse connections. Close shared connections when you finish administrative work.

```sshconfig
Host martini cs-joker pve-fizz pve-gin pve-ramos
    ControlMaster auto
    ControlPath ~/.ssh/cm-%C
    ControlPersist 10m
```

Check the host key fingerprint against a trusted record before accepting a new host key.

### CloudStack KVM host

Run `ssh cs-joker`. On the host, verify the account and sudo access.

```bash
hostname -s
id -un
sudo -k
sudo -v
sudo id -un
sudo -k
```

The first two commands should print `joker` and `bacchus`. At the sudo prompt, enter the host-specific `bacchus` password from the team's password manager. The privileged command should print `root`.

### Proxmox VE host

Run one of `ssh pve-fizz`, `ssh pve-gin` or `ssh pve-ramos`. Confirm the host and account with `hostname -s` and `id -un` before making changes. The account should be `root`. Proxmox web sign-in and host-to-host authentication use separate credentials.

## Troubleshooting and sign-out

- If SSH reports `Permission denied (publickey)`, check which hop failed. Verify the personal account for `martini` and your regular membership for the target. Use `opkssh inspect "$HOME/.ssh/id_bacchus-cert.pub"` to inspect the issuer and group claim locally. Treat the certificate and inspection output as sensitive.
- To check a fresh login, run `ssh -O exit cs-joker` first if you use connection sharing. Substitute the host alias you actually used.
- To sign out, stop the renewal command with Ctrl+C, close your SSH sessions and exit any shared connections. Then run `opkssh logout -i "$HOME/.ssh/id_bacchus"` on Linux or macOS, or `opkssh logout -i "$HOME\.ssh\id_bacchus"` in PowerShell.
