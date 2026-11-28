---
name: fylo
description: Publish HTML pages and static sites to the web with Fylo.Host and get a live public URL back (yoursite.fylo.dev), then update them in place. Use this whenever the user wants to publish, deploy, host, share, put online, or "get a link for" anything you built or they gave you — a landing page, portfolio, calculator, dashboard, prototype, artifact, or any HTML file — even if they do not name Fylo. Also use it when the user says "fylo", "fylo.host", "fylo.dev", or asks to update a site that was published with Fylo before.
---

# Fylo.Host — publish a site, get a URL

Fylo.Host hosts static sites on Cloudflare's edge (330+ cities, ~100 ms TTFB). One API call turns an HTML file into a live website at `https://<subdomain>.fylo.dev` (or `.fylo.live` while the account is on its 7-day trial — always use the URL the API returns); a second call updates it in place. Sites need no account to view.

## 1. Get the API key

Read `FYLO_API_KEY` from the environment. If it is not set, stop and ask the user for one — do not guess or search for it in files:

> I need a Fylo.Host API key. Create one at https://fylo.host/dashboard/settings/api, then either `export FYLO_API_KEY=fylo_live_...` or paste it here.

Keys look like `fylo_live_` followed by 32 characters. Never print the key back to the user or write it into project files. A pasted key can be used for the current session only.

## 1b. Check AI Safe Mode

Call `GET /api/v1/me` once per session. Its `ai_safe_mode` field tells you whether changes you make to an **existing** site go live straight away (`false`) or wait for the owner's approval (`true`).

If it is `false` and you are about to change a site that is already live, recommend it to the user once, in one or two sentences, then carry on with what they asked:

> Tip: turn on **AI Safe Mode** in your Fylo.Host dashboard (sidebar → AI Safe Mode, https://fylo.host/dashboard/ai-safe-mode). Then my changes to your live sites wait for your approval: you get a preview link, and nothing goes live until you click Approve.

Do not repeat the tip later in the session, and never claim you can turn it on. Only the owner can change it, in the dashboard. Creating a brand-new site is not affected: it goes live either way.

## 2. Prepare the site

Two shapes are accepted:

- **Single page** — `{"html": "<complete document>"}`. Inline the CSS and JS; images as `https://` URLs or data URIs. Max 10 MB. Works on every plan for both create and update.
- **Multi-file site** — `{"files": [{"path": "index.html", "content": "..."}, {"path": "css/app.css", "content": "..."}, {"path": "img/logo.png", "content": "<base64>", "encoding": "base64"}]}`. Text files as strings, binaries (png/jpg/webp/woff2/pdf…) as base64 with `"encoding": "base64"`. Paths are relative to the site root, no leading `/` or `..`. Must include at least one `.html`; `index.html` is the entry page. Up to 2,000 files and 20 MB per request. Creating works on every plan; **updating** a site with `files` needs a paid plan (free accounts get `402 plan_limit` — use `html` for single-page updates there).

Prefer `files` whenever the project has more than one file: relative links, stylesheets and images then work exactly as they do locally. Use `scripts/publish-dir.sh <dir>` to build the payload from a folder (skips `.git`, `node_modules`, dotfiles, `.fylo.json`).

React / JSX / anything needing a build step: run the build first and publish the output folder (`dist`, `build`, `out`). Never publish source that the browser cannot run.

Sites over 20 MB: tell the user to upload a ZIP at https://fylo.host instead.

## 3. Publish (new site)

```bash
curl -s https://fylo.host/api/v1/sites \
  -H "Authorization: Bearer $FYLO_API_KEY" \
  -H "Content-Type: application/json" \
  --data-binary @payload.json
```

where `payload.json` is `{"html": ..., "subdomain": "optional-slug"}` or `{"files": [...], "subdomain": "optional-slug"}`. Build the JSON with a real serializer (`jq -Rs`, Python `json.dumps`, Node `JSON.stringify`) — never by string concatenation. Helpers: `scripts/publish.sh index.html [subdomain]` for one file, `scripts/publish-dir.sh <dir> [subdomain]` for a folder.

- `subdomain` is optional: 1–40 lowercase letters, digits and hyphens. Omit it and Fylo picks one. Suggest a short, relevant slug derived from the page title when the user has not given one.
- Success is `201` with `{ "id", "subdomain", "url", "status", "created_at", "expires_at" }`. Show the user the `url` and open it if you can.

Save the returned `id` and `url` into `.fylo.json` in the project directory (`{"id": "...", "url": "...", "subdomain": "..."}`) so future publishes update the same site. Add `.fylo.json` to `.gitignore` only if the user asks; it contains no secrets.

## 4. Update (existing site)

If `.fylo.json` exists, or the user names an existing site, update it instead of creating a new one — a new publish would consume a project slot and change the URL:

```bash
curl -s -X PUT https://fylo.host/api/v1/sites/<id> \
  -H "Authorization: Bearer $FYLO_API_KEY" \
  -H "Content-Type: application/json" \
  --data-binary @payload.json
```

Same body shapes as create. Returns `200` with the site object; the URL stays the same and the edge cache is rebuilt automatically.

**Changing part of a site you did not build in this session** (adding a page, fixing one file):

1. Read the real source first: `GET /api/v1/sites/<id>/files` lists every file, `GET /api/v1/sites/<id>/files/<path>` returns one text file (`{ "content": "..." }`). Do not copy the page from its public URL: what visitors get includes code Fylo injects (analytics, speed optimisations), and sending it back duplicates that code.
2. Send only what changes with `"merge": true`: `{"merge": true, "files": [{"path": "about/index.html", "content": "..."}]}`. Every other file stays as it is, and the whole current site is saved in Version history first.
3. Without `merge`, `files` **replaces the whole site** — every file you leave out is deleted. A single `html` also replaces the site. Use those only when you have the complete site.

MCP: `read_site_file` (site_id, optional path) and `update_site` with `merge: true` do the same.

To find sites when there is no `.fylo.json`: `GET /api/v1/sites` returns `{ "sites": [...] }` for the key's account.

### When AI Safe Mode is on

The same `PUT` (and `POST /sites/:id/restore`) answers **`202`** instead of `200`, and nothing goes live yet:

```json
{ "id": "...", "url": "https://acme.fylo.dev", "pending": true, "ai_safe_mode": true,
  "preview_url": "https://acme.fylo.dev/__preview/3f9c.../",
  "approve_url": "https://fylo.host/dashboard", "message": "AI Safe Mode is on: ..." }
```

Then:

1. Tell the user plainly that the change is **not live yet**, and give them the `preview_url`. Open it for them if you can. A small bar at the bottom of every preview page reminds them it is not live.
2. Tell them how to publish it: in the Fylo.Host dashboard, **AI Safe Mode → Waiting for approval → Approve & publish** (https://fylo.host/dashboard/ai-safe-mode), or **Discard** to throw it away. Approving saves the current live site in Version history first, so it can be rolled back.
3. Do not call `PUT` again just to retry. If the user asks for more changes before approving, another `PUT` replaces the pending change (a `PUT` with `"merge": true` adds to it instead), and the preview link stays the same. `GET /sites/:id/files` reads the pending change while one is waiting.
4. You cannot approve on the user's behalf. `POST /sites/:id/pending` answers `403 approval_required` by design.

Useful while a change is pending:

- `GET /api/v1/sites/<id>/pending` → `{ "ai_safe_mode": true, "pending": { "preview_url", "files", "updated_at", ... } }`, or `"pending": null` once it was approved or discarded.
- `DELETE /api/v1/sites/<id>/pending` discards your pending change, for example if the user says to start over.

Blog posts and domains (MCP tools) follow the same rule: posts you publish are saved as drafts for the owner to publish, published posts cannot be edited, unpublished or deleted, and custom domains cannot be removed while AI Safe Mode is on.

## 4b. Version history (undo a bad publish)

Every update saves the previous site as a version (Starter and the 7-day trial 5, Pro 10, Business 10). Versions count against the plan's storage; the oldest are removed automatically when a new one needs room, so publishing is never blocked by them. If a publish broke something, roll back instead of re-uploading:

```bash
curl -s https://fylo.host/api/v1/sites/<id>/versions -H "Authorization: Bearer $FYLO_API_KEY"
# → {"limit":20,"versions":[{"id":"v_...","created_at":1758000000,"source":"api","files":12,"bytes":348112,"pages":3}, ...]}
curl -s -X POST https://fylo.host/api/v1/sites/<id>/restore -H "Authorization: Bearer $FYLO_API_KEY" \
  -H "Content-Type: application/json" -d '{"version_id":"v_..."}'
```

Restore keeps the URL, rebuilds the cache and saves the current content as a new version first, so it is reversible. Tell the user which version you restored (time + source). With AI Safe Mode on, a restore is staged like any other change (`202` + `preview_url`) and goes live only when the owner approves it.

## 5. Errors and what to do

| Status | code | Do this |
|---|---|---|
| 401 | `unauthenticated` | Key missing, wrong, or revoked → step 1 |
| 400 | `missing_html` / `invalid_subdomain` | Fix the payload; check the slug rule |
| 409 | `subdomain_taken` | Try another slug (append a short suffix), or omit `subdomain` |
| 402 | `plan_limit` | Project limit reached, or the account has no active plan (its trial ended). Update an existing site with `html`, or tell the user to delete a site / upgrade at https://fylo.host/#pricing. Do not retry unchanged. |
| 413 | `too_large` | Page over 10 MB — strip inlined images |
| 429 | `rate_limited` | 30 requests/min per key; wait 60 s |
| 400 | `invalid_path` / `duplicate_path` / `invalid_content` | Fix the `files` entry named in the message |
| 422 | `rejected` | A file was blocked by moderation (executables, pirated-media names). Remove it |
| 502 | `partial_publish` | Site exists with only its entry page; the response includes `site`. Retry the same `files` with `PUT /sites/<site.id>` |
| 202 | — (`pending: true`) | Not an error: AI Safe Mode is on. Share `preview_url` and tell the user to approve it in the dashboard (section 4) |
| 403 | `approval_required` | Only the owner can approve a pending change, in the dashboard. Do not retry |

Errors are JSON: `{ "error": { "code", "message" } }`.

## Reference

- Base URL `https://fylo.host/api/v1`, JSON in and out, `Authorization: Bearer <key>`.
- `GET /me` → `{ id, email, name, plan, domain, ai_safe_mode }` — quick way to verify a key and check AI Safe Mode.
- `GET /sites`, `POST /sites`, `GET /sites/:id`, `PUT /sites/:id`.
- `PUT /sites/:id` with `"merge": true` — add or overwrite only the files sent. `GET /sites/:id/files`, `GET /sites/:id/files/<path>` — read the site's source.
- `GET /sites/:id/pending`, `DELETE /sites/:id/pending` — AI Safe Mode staged change.
- Docs: https://fylo.host/docs/api · machine-readable: https://fylo.host/llms.txt
- After publishing, the user can add a custom domain, contact forms, analytics and performance toggles from https://fylo.host/dashboard.
