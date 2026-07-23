# s8sskills / fastly

Serverless skills for **Fastly** — reusable, agent-ready instructions that
teach your AI coding agent how to build and deploy on Fastly's edge network,
including Compute (WebAssembly at the edge).

Part of [s8sskills](https://s8sskills.com): one skill pack per cloud vendor.

## Install

Install every skill in this pack into your agent (Claude Code, etc.):

```sh
npx skills add s8sskills/fastly
```

Or install a single skill:

```sh
npx skills add https://github.com/s8sskills/fastly/tree/main/skills/fastly-compute-deploy
```

`npx skills` is the open agent-skills installer ([vercel-labs/skills](https://github.com/vercel-labs/skills)).
It drops each skill into your agent's skills directory (e.g. `.claude/skills/`),
where the agent picks it up automatically when a task matches the skill's
`description`.

## Skills

| Skill | What it does |
| --- | --- |
| [`fastly-project-setup`](skills/fastly-project-setup/SKILL.md) | Fastly CLI install, API-token auth, profiles, and verification. Foundation the others build on. |
| [`fastly-compute-deploy`](skills/fastly-compute-deploy/SKILL.md) | Init, locally run, and deploy a Fastly Compute service (JS/TS/Rust/Go → Wasm at the edge), with backends and log tailing. |

## Layout

Skills follow the standard discovery layout — one directory per skill, each with
a `SKILL.md` whose YAML frontmatter declares `name` and `description`:

```
skills/
  fastly-project-setup/SKILL.md
  fastly-compute-deploy/SKILL.md
```

## Contributing

New Fastly skill ideas welcome (VCL services, KV Store / Config Store /
Secret Store, logging endpoints, TLS & domains, CI pipelines for Compute).
Add a `skills/<name>/SKILL.md` with `name` + `description` frontmatter and open
a PR. Keep each skill focused on one task, with concrete commands and a
verification step.

## License

See [LICENSE](LICENSE).
