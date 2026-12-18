---
name: icm-folder-system-rig
description: "The two-text-file business operating system - 00-START-HERE.md, 01-SETUP.md, a CLAUDE.md map and a Context.md per folder - run over several businesses with one AI agent at the desk. Use when asked to 'set up a business folder system', 'organise my clients and ops into folders', 'how do I stop re-explaining my business to my AI', or to use the ICM folder system for offers, clients, content, ops and follow-up. RIG layer over oathdriven/icm-folder-system."
---

# ICM Folder System (RIG layer over oathdriven/icm-folder-system)

**Two text files and a folder. That is the whole system.**

This is the setup the author runs several businesses on: offers, clients, content, ops,
follow-up. One AI agent sits at the desk and it can read. The goal is not code — it is
that your AI stops asking you to re-explain your own business every morning.

Upstream's files are untouched. Only `rig/` is RIG-owned.

- Fork: `https://github.com/mrodgersjs-web/icm-folder-system` (fork of `oathdriven/icm-folder-system`, MIT)
- Upstream pinned: `613cfd5`
- Upstream files: `00-START-HERE.md` (you, 2 minutes), `01-SETUP.md` (you, 20 minutes),
  `CLAUDE.md` (your AI, the map, **never edit it**), `Context.md` (both), `TEARDOWN.md`,
  and `ops/` with `clients/` and `archive/`

## The division of labour

| File | Who | What |
|------|-----|------|
| `00-START-HERE.md` | You | 2 minutes. Which of the two ways in is yours |
| `01-SETUP.md` | You | 20 minutes, start to finish. Nothing to install |
| `CLAUDE.md` | Your AI | The map. **Never edit it** |
| `Context.md` | Both | You write it, your AI reads it |
| `TEARDOWN.md` | You, later | What you are already paying for |

That split is the design. The human owns the intent; the AI owns the map. A `Context.md`
per folder carries what that folder is for.

## When to reach for it

- You run a small business and want the AI to hold the operating context: offers,
  clients, content, ops, follow-up.
- You want a system with **nothing to install** — no CLI, no runtime, no dependency.
- You want the folders to be readable by a human in ten seconds and by an agent in one
  read.

## When not to

- You need a multi-stage pipeline with review gates. This is a folder system, not a
  pipeline. Use `/icm-workspace-builder-rig`.
- You need to retrofit an existing repo. Use `/icm-retrofit`.
- You have many agents coordinating. This is designed for **one** agent at the desk.

## RIG gates (binding)

- **Gate-D.** Writing folders is internal and needs no gate. Publishing, sending a
  client email, invoicing, or anything outward stays `DRAFT_ONLY_AWAITING_MIKE` with
  `send_executed=false`. Source: `~/.aside/u/0/doctrine/outward-actions.md`.
- **Jev before done.** Run the hosted `rig-s1gate` check on the artifact before calling
  work finished. A classifier that cannot be reached means DEFERRED, never
  self-certified. Source: `~/.aside/u/0/doctrine/jev-and-verification.md`.
- **No secrets and no client PII in the folders.** This is the one to watch: a client
  folder is full of personal data. Keep credentials out, keep client detail scoped to
  that client's own folder, and never copy a client's facts into a shared or reusable
  file. Keychain names only. Source:
  `~/.aside/u/0/doctrine/models-and-secrets.md`.
- **Proof-or-it-didn't-happen.** A done-claim is bound to the read-back of the actual
  folders and `Context.md` files, taken through a different path than the one that wrote
  them. Source: `~/.aside/u/0/AGENTS.md`, "Done is proven by output/path/read-back".

## RIG traps

- **Never edit `CLAUDE.md`.** It is the AI's map. The human writes `Context.md`; the AI
  maintains the map. Editing the map by hand is how it goes stale.
- **`Context.md` is case-sensitive in the upstream layout** — `Context.md` in the root
  and in `ops/clients/example-acme-roofing/`. Match the existing casing exactly or the
  agent will not find it.
- **Client folders hold real personal data.** A "simple folder system" is still a
  place where client records live. Apply the same care as any production system.
- **`TEARDOWN.md` exists.** Before adding another subscription or tool, read what the
  author says you are already paying for. That is the point of shipping it.
- **One agent, not a swarm.** This does not scale to many agents; it is designed for one
  agent reading one desk.
- **The upstream is a template, not a product.** Take the shape, write your own content.

## Files

| Path | What it is |
|------|------------|
| `00-START-HERE.md` | The 2-minute entry point |
| `01-SETUP.md` | The 20-minute setup sheet |
| `CLAUDE.md` | The map. AI-maintained |
| `Context.md` | The root context. You write it |
| `TEARDOWN.md` | What you are already paying for |
| `ops/clients/` | Per-client folders, each with its own `Context.md` |
| `ops/archive/` | Archive area |
| `rig/SKILL.md` | This layer |

## Terms

- **The desk** — the single working folder an agent reads.
- **The map** — `CLAUDE.md`. AI-maintained, human-read-only.
- **`Context.md`** — the per-folder intent file. Human-written.
- **Client folder** — one folder per client with its own context.
- **Teardown** — the read-before-you-buy document.

## Limits

- The upstream is a template with example content, not a finished business system.
- It assumes one AI agent at one desk.
- It has no script-backed checker, no plan/apply/rollback and no rollback.
- "Nothing to install" is a strength and a limit: there is no verification, so the
  structure stays as good as the human keeps it.
- This layer documents and installs the template. It does not host it; the fork is the
  source of truth for file contents.

## Sources

- `README.md` — the two-text-file framing, the "you stop re-explaining your business"
  goal, the file table, the "nothing to install" claim, the `filesnfolders.com`
  download path
- `00-START-HERE.md` — the 2-minute entry point and the two ways in
- `01-SETUP.md` — the 20-minute setup sheet
- `CLAUDE.md` — the map contract
- `ops/clients/example-acme-roofing/` — the per-client example, with its own
  `Context.md`, `calls/` and `proposals/`
- `LICENSE` — MIT
- RIG gates | `~/.aside/u/0/doctrine/outward-actions.md`;
  `~/.aside/u/0/doctrine/jev-and-verification.md`;
  `~/.aside/u/0/doctrine/models-and-secrets.md`; `~/.aside/u/0/AGENTS.md`
- Fork provenance | <https://github.com/mrodgersjs-web/icm-folder-system> at `613cfd5`;
  upstream <https://github.com/oathdriven/icm-folder-system> at `613cfd5`; both MIT
