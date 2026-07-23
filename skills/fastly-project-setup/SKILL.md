---
name: fastly-project-setup
description: Use when setting up the Fastly CLI, authenticating with a Fastly API token, or when the user mentions "fastly", "Fastly Compute", "edge compute setup", or gets auth/token errors from fastly commands. Covers CLI install, token creation, profiles, and verification.
---

# Fastly CLI Setup & Authentication

The `fastly` CLI is the one tool for everything Fastly: Compute services, CDN
config, logging, and secrets. Every other Fastly skill assumes this one is done.

## 1. Install the CLI

- **macOS:** `brew install fastly/tap/fastly`
- **Windows:** `scoop install fastly`
- **Linux:** install the `.deb`/`.rpm`/`.apk` from the
  [releases page](https://github.com/fastly/cli/releases) with your package
  manager (e.g. `sudo dpkg -i fastly_*.deb`), or `go install github.com/fastly/cli/cmd/fastly@latest`

Verify:

```sh
fastly version
```

## 2. Create an API token

The CLI authenticates with a personal API token, not a password.

1. In the Fastly web UI: **Account → API tokens → Personal tokens → Create token**
   (https://manage.fastly.com/account/personal/tokens).
2. Scope: `global` for full control, or narrower (e.g. `global:read` plus
   per-service write) if this machine only deploys one service.
3. Copy the token immediately — it is shown once.

Tokens are secrets. Never commit them; pass them to CI via the platform's
secret store (`FASTLY_API_TOKEN` env var is honored by the CLI).

## 3. Authenticate

Interactive (stores a profile in `~/.fastly/config.toml`):

```sh
fastly profile create
```

Paste the token when prompted. For multiple accounts, create named profiles and
switch with `fastly profile switch NAME`.

Non-interactive / CI:

```sh
export FASTLY_API_TOKEN=...   # from the CI secret store
```

The env var takes precedence over profiles — nothing else to configure.

## 4. Verify

```sh
fastly whoami
```

Expected: your user, customer/account name, and token scope. If this prints
your account, setup is complete.

## Troubleshooting

- **`401 Unauthorized` / `provided credentials are invalid`** — token expired,
  revoked, or pasted with whitespace. Create a fresh token and re-run
  `fastly profile update`.
- **`no profiles configured`** — `fastly profile create` was never run and
  `FASTLY_API_TOKEN` is unset.
- **Wrong account** — `fastly profile list` then `fastly profile switch NAME`.
- **CLI too old** (missing subcommands): `fastly update` upgrades in place, or
  re-install via your package manager.
