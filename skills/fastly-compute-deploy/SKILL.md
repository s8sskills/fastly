---
name: fastly-compute-deploy
description: Use when building or deploying a Fastly Compute service (WebAssembly at the edge), or when the user mentions "fastly compute", "compute@edge", "edgecompute.app", "fastly deploy", or wants JS/TS/Rust/Go code running on Fastly's edge network. Covers init, local dev, deploy, and verification.
---

# Deploy a Fastly Compute Service

Fastly Compute runs your code as WebAssembly on Fastly's edge POPs: no servers,
no regions to pick, cold starts in microseconds. JavaScript, TypeScript, Rust,
and Go are first-class.

Requires an authenticated `fastly` CLI — do `fastly-project-setup` first.

## 1. Initialize the project

New project (interactive picker for language + starter kit):

```sh
fastly compute init
```

This scaffolds the app and writes `fastly.toml` (the service manifest —
commit it). For an existing repo, run it in the project root; it detects the
language from the sources where it can.

Language toolchains you'll need on PATH:

- **JS/TS:** Node 18+ (the build uses `npm` scripts)
- **Rust:** `rustup target add wasm32-wasip1`
- **Go:** Go 1.21+ (built with the standard toolchain's wasm support)

## 2. Run it locally

```sh
fastly compute serve
```

Builds the Wasm binary and serves it on `http://127.0.0.1:7676` under Viceroy,
the local Compute runtime. Iterate here before touching production; `--watch`
rebuilds on file changes.

## 3. Deploy

```sh
fastly compute publish
```

`publish` = build + deploy. On the first run it prompts to create the service
and gives it a free `https://<name>.edgecompute.app` domain; subsequent runs
create and activate a new service version. The service id gets recorded in
`fastly.toml`.

Backends (origins your code fetches from) can be created at the first-deploy
prompt, or later:

```sh
fastly backend create --version=latest --autoclone --name=origin_api --address=api.example.com --port=443
fastly service-version activate --version=latest
```

## 4. Verify

```sh
fastly compute status
curl -i https://<name>.edgecompute.app/
```

Expected: `status` shows the active version; curl returns your app's response
with an `x-served-by` header naming a Fastly POP.

Tail live logs while testing:

```sh
fastly log-tail
```

## Troubleshooting

- **Build fails before deploy** — the language toolchain is missing (see the
  list in step 1). The error names the missing tool; install it and re-run.
- **`fastly.toml` has no service_id but the service exists** — someone deployed
  from another checkout. `fastly service list`, then add
  `service_id = "..."` to `fastly.toml` (or pass `--service-id`).
- **Fetch to a backend fails at the edge but worked locally** — Viceroy allows
  arbitrary hosts locally; production only reaches declared backends. Create
  the backend (step 3) and reference it by name in your code.
- **Changes deployed but responses unchanged** — the new version may not be
  activated: `fastly service-version list`, then
  `fastly service-version activate --version=N`.
