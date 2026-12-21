# OPKSSH for CloudStack hosts

Bacchus regular members can sign in to the CloudStack KVM hosts as `bacchus` with their Bacchus Google Workspace account. Auth0 includes the membership claim in the ID token. The SSH server checks the issuer, application, group and token expiry at login.

## Prerequisites

- Install the OpenSSH client and [OPKSSH v0.20.0](https://github.com/openpubkey/opkssh/releases/tag/v0.20.0) for your operating system and CPU architecture. Put the `opkssh` executable on your `PATH`.
- Configure your personal SSH access to the `martini` jump host. The jump host uses your own SNUCSE account.
- Choose a host you administer. The examples use `joker.snucse.org`.

Run `opkssh --version` and `ssh -G martini` to check the client and the jump host configuration. The second command prints the configuration without connecting.

## Configure the provider

Save the following YAML in `~/.ssh/bacchus-opkssh.yml`. On Windows, use `$HOME\.ssh\bacchus-opkssh.yml`. Keep the final slash in the Auth0 issuer. It is part of the issuer in the signed token.

```yaml
default_provider: bacchus
providers:
  - alias: bacchus
    issuer: https://dev-1p1l3bz6kxwkga5k.us.auth0.com/
    client_id: wJSxEaUpPme4QmIlpcDQgqohzpX0ErbG
    scopes: openid email profile
    redirect_uris:
      - http://localhost:3000/login-callback
      - http://localhost:10001/login-callback
      - http://localhost:11110/login-callback
```

## Sign in

Run the login command on the computer where you use SSH. Choose your Bacchus Workspace account in the browser. OPKSSH creates a dedicated key pair and a short-lived certificate. Keep the private key on this computer.

### Linux and macOS

```bash
opkssh login bacchus --config-path "$HOME/.ssh/bacchus-opkssh.yml" -i "$HOME/.ssh/id_bacchus"
opkssh inspect "$HOME/.ssh/id_bacchus-cert.pub"
```

### Windows PowerShell

```powershell
opkssh login bacchus --config-path "$HOME\.ssh\bacchus-opkssh.yml" -i "$HOME\.ssh\id_bacchus"
opkssh inspect "$HOME\.ssh\id_bacchus-cert.pub"
```

## Connect through martini

Add a host entry to `~/.ssh/config` before any matching wildcard entries. If you already have a matching entry, update it in place. Keep the personal identity settings for `martini` separate.

```sshconfig
Host cs-joker
    HostName joker.snucse.org
    User bacchus
    ProxyJump martini
    IdentityFile ~/.ssh/id_bacchus
    CertificateFile ~/.ssh/id_bacchus-cert.pub
    IdentitiesOnly yes
    ForwardAgent no
```

On Linux and macOS, use connection sharing for repeated commands. Add these lines to the same host entry and to the existing `Host martini` entry.

```sshconfig
    ControlMaster auto
    ControlPath ~/.ssh/cm-%C
    ControlPersist 10m
```

Run `ssh cs-joker`. Check the host key fingerprint against a trusted record before accepting a new host key. After connecting, verify your account and check sudo access.

```bash
hostname -s
id -un
sudo -k
sudo -v
sudo id -un
sudo -k
```

The first two commands should print `joker` and `bacchus`. For the sudo prompt, use the host-specific `bacchus` password from the team's password manager. The privileged command should print `root`. SSH password login is disabled.

## Renewal and troubleshooting

- Run the login command again when the one-hour Auth0 token expires. An existing SSH connection can outlive the certificate. On clients using connection sharing, run `ssh -O exit cs-joker` to close the shared connection before testing a new login.
- If you see `Permission denied (publickey)`, check which hop failed. Verify your personal account for `martini` and your Workspace membership for the destination. Use `opkssh inspect` locally to check the issuer, audience, expiry and regular member group. Treat certificates and inspection output as sensitive.
- To sign out, close your SSH connections and run `opkssh logout -i "$HOME/.ssh/id_bacchus"` on Linux or macOS, or `opkssh logout -i "$HOME\.ssh\id_bacchus"` in PowerShell.
