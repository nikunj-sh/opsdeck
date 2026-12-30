# OpsDeck — Terminal & DevOps Cheat-Sheet & Command Generator

A sleek, **single-file**, 100% client-side DevOps cheat-sheet, interactive CLI command generator and **DevOps/SRE prompt library** for Claude Code and other AI assistants.
No backend, no build step, no telemetry — open `index.html` and go. Works fully offline.

**🌐 Live:** [opsdeck.nikunjvasava.me](https://opsdeck.nikunjvasava.me) · **Repo:** [nikunj-sh/opsdeck](https://github.com/nikunj-sh/opsdeck)

![stack](https://img.shields.io/badge/stack-Tailwind%20%C2%B7%20Alpine.js%20%C2%B7%20Fuse.js-10b981)

## Features

### 🔎 Global keyboard navigation & search
- `⌘K` / `Ctrl+K` or `/` focuses the omni-search bar, `Esc` clears it.
- Fuzzy search (Fuse.js) across titles, commands, descriptions, categories and tags, with match highlighting.
- Category filter pills: **All · Kubernetes · Linux/SysAdmin · Docker & Containers · Git · Networking & SSL**.

### 🛠️ Interactive command builders
Toggle options and get a copy-ready one-liner:
- **Kubernetes Debugger** — exec, ephemeral `debug` container (`--image=busybox`), streaming logs (`--tail`/`--follow`), and multi-port-forwarding.
- **Chmod Visualizer** — R/W/X matrix → live octal (`755`), symbolic (`u=rwx,go=rx`) and full `chmod` command, plus presets and `-R`.
- **Rsync & Archive Generator** — dry-run, `-avzP`, `--delete`, over-SSH, and repeatable `--exclude` entries.
- **K8s Secret & Base64 Tool** — encode/decode strings or decode a whole Secret `data:` block, **entirely in-memory** (nothing is uploaded).
- **OpenSSL / TLS Inspector** — remote expiry check, read cert details, key↔CSR↔cert match, full chain, and CSR generation.

### 📋 Curated snippet vault
High-value, one-click-copy commands for Linux I/O & process triage, Docker housekeeping, advanced Git, Kubernetes and Networking/SSL. Copy strips a leading `$` and shows a "Copied!" transition + toast.

### ⭐ Custom snippets
Add your own commands — saved to `localStorage`, private to your browser, and included in search.

### 🪄 DevOps/SRE prompt library
Switch to **Prompts** (top-left toggle, remembered between visits) for 39 day-to-day prompts:
**Incident Response · Kubernetes · IaC (Terraform / Helm) · CI/CD · Observability · Security · Cloud Cost · Postmortems & Docs · Scripting**.
- **Fill-in fields** — `{{pod}}`, `{{namespace}}`, `{{logs}}`… become inputs with a live preview (filled values in blue, blanks in amber).
- **Copy prompt** — the filled-in text, ready for Claude Code, Claude.ai, Copilot, ChatGPT or anything else.
- **Copy as Claude Code command** (✱ button) — copies a shell one-liner that writes `.claude/commands/<slug>.md`. Run it in your repo, then use e.g. `/debug-crashloopbackoff my-pod my-ns`. Short fields become `$1`, `$2`…; long fields (logs, plans) are left for the agent to gather itself.
- **Safety guardrails** (on by default) — appends read-only-first rules: show commands before running, ask before mutating anything, never print secrets.
- **Your prompts** — add your own with `{{fields}}`, saved to `localStorage` and included in search.

## Run it

Just open the file:

```bash
open index.html          # macOS
```

Or serve it (recommended so CDN fonts/icons load cleanly):

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Tech
Single `index.html` using CDN-hosted **Tailwind CSS**, **FontAwesome**, **Alpine.js** (+ collapse plugin) and **Fuse.js**. JetBrains Mono / Fira Code for code blocks.

> Note: CDNs require a network on first load; after that the browser cache keeps it working offline. For a truly air-gapped copy, vendor the CDN assets locally.
