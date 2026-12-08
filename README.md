# Fylo.Host skill for AI agents

Teaches Claude Code, Codex, Cursor and any other agent that reads skills how to publish an HTML page or a whole static site to [Fylo.Host](https://fylo.host) and get a live URL back — `*.fylo.dev` on a paid plan, `*.fylo.live` during the 7-day trial — and how to update it afterwards.

## Publishing from a chat app instead?

Claude, ChatGPT, Cursor and other MCP clients can connect `https://fylo.host/mcp` directly (OAuth, no key) — see https://fylo.host/docs/api#mcp. This skill is for coding agents that run on your machine.

## Install

```bash
npx skills add raviblogger/fylo-host-skill --skill fylo -g
```

Or copy `skills/fylo/` into your agent's skills directory.

## Use

You need a Fylo.Host account. Every new account starts with a 7-day free trial of the Starter plan (2 sites, 500 MB, no card); after that a paid plan keeps sites online — see https://fylo.host/#pricing.

Get an API key at https://fylo.host/dashboard/settings/api, then:

```bash
export FYLO_API_KEY=fylo_live_...
```

and tell your agent: *"publish this to Fylo"*. It will call `POST https://fylo.host/api/v1/sites`, show you the URL, and remember the site id in `.fylo.json` so the next "publish" updates the same URL.

Manual: `skills/fylo/scripts/publish.sh index.html [subdomain]` (one file) or `skills/fylo/scripts/publish-dir.sh ./dist [subdomain]` (a folder).

## AI Safe Mode

Worried an agent will break your live site? Turn on **AI Safe Mode** in the dashboard (sidebar → AI Safe Mode, https://fylo.host/dashboard/ai-safe-mode). It protects four parts, and you can switch off any part you want agents to handle on their own:

| Part | What it does |
|---|---|
| **Website** | Page and file changes and restores wait for your approval. Agents cannot remove a custom domain. |
| **Blog** | Posts are saved as drafts. Agents cannot change published posts or turn a blog back on. |
| **Forms** | Agents cannot turn off a form, change its settings or delete leads. |
| **Performance** | Agents cannot change performance settings. |

For website changes the agent gets a preview link instead of publishing, and you click **Approve & publish** (or **Discard**) on the same page, under Waiting for approval. Approving saves the current site in Version history first, so every change can be rolled back. New sites still go live straight away.

The skill checks which parts are on, tells you when a change will go live without approval, and suggests AI Safe Mode when it is off.

## API

Docs: https://fylo.host/docs/api · for agents: https://fylo.host/llms.txt

## License

MIT
