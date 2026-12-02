# Changelog

## 2026-12-02 — PenguinHarness 0.2.20

- `PENGUIN_VERSION` 0.2.18 → 0.2.20 (`hiyouga/penguinharness:0.2.20`, 0.2.19 plus fixes). The wrapper is unchanged: upstream's entrypoint script is byte-identical to 0.2.18, and the image's user, data root and environment are the same.
- 0.2.19 turns the Project's home screen into an **App Center**: Models, Plugins, Machines, Cost Center and the Self-Evolution Workbench are now system apps on it instead of sidebar entries. Plugins become a market; workbench history is kept as git commits on the volume (no system git needed); theme packs; Plan mode and Storage plugins.
- New Projects start with no default model, and a first-run guide asks for one. Existing Projects keep theirs.
- 0.2.20 fixes the plugin market's index reader (it refused the whole published index) and makes a workbench that fails to load offer **Fix with AI** and **Report**.
- HTTP API: agent export/import moved to `GET …/agents/:agentId/archive` and `POST …/agents/import`; deleting an organization answers 200 with a report instead of 204. The web app already uses the new routes; only a custom client needs changing.

### Upgrading an existing deployment

Back up the volume first. The first start of 0.2.19 or later moves every Project to `/data/projects/<project_id>/` once and leaves a link at the old place; it cannot be undone by going back to 0.2.18. **A Project named `projects` keeps the server from starting** — before upgrading, export its agents, import them into another Project and delete it. An agent with the id `system_agent` blocks the new system agent for that Project. Run **Update kernel** on the **Agents** page to bring existing agents the new default prompt rules.

Verified locally with the template's Dockerfile and entrypoint: a 0.2.18 volume with a file in its default Project upgraded in place (`[layout] moved the Project default_project to /data/projects/default_project`), the file, the install id and the sign-in survived, the generated password signed in (200) and a wrong one got 401, the server ran as uid 1000 under tini, `/api/install` answered 200 with `Host: healthcheck.railway.app`, and SIGTERM exited 0. A fresh linux/amd64 0.2.20 boot printed no claim link, and the container still refuses to start without the variable.

## 2026-11-02 — PenguinHarness 0.2.18

- `PENGUIN_VERSION` 0.2.16 → 0.2.18 (`hiyouga/penguinharness:0.2.18`). The wrapper is unchanged.
- **Security fixes:** behind a trusted proxy (this template sets `PENGUIN_TRUST_PROXY=1`) the origin check compares `Origin` with the forwarded scheme on the raw `Host`, accepts only single-value forwarded headers, and refuses a write or socket handshake whose `Sec-Fetch-Site` is not `same-origin`; a write must come from the app's own pages; 95 dependency alerts closed (MCP SDK, hono, body-parser, zod).
- The API socket moved from the terminal stream address to `GET /api/socket`. The web app uses the new address; only a custom client that opened the old one needs changing.
- Settled schedule tasks are archived into `schedule/expired/`.

### Upgrading an existing deployment

Back up the volume first. A browser on a different origin than the service's domain can no longer write; use the Railway domain or a custom domain attached to this service.

## 2026-10-16 — PenguinHarness 0.2.16

- `PENGUIN_VERSION` 0.2.11 → 0.2.16 (`hiyouga/penguinharness:0.2.16`). The wrapper is unchanged: upstream's entrypoint, user and data root are the same.
- **Security fix: model keys no longer leak to gateways (0.2.15).** A model entry with no `api_key` used to fall back to `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` from the environment whatever its base URL, so a keyless row in a gateway group (OpenRouter, TokenDance, `custom`, `vllm` and similar) sent your own vendor key to that gateway. Environment keys now apply only to the vendor's own endpoint. This template sets no provider keys; if you added them as service variables for a gateway row, give that row its own key on the Models page.
- Also security-related: sign-in gates are mounted on each protected route group (a path no group serves answers 404 instead of 401), a sign-in for an unknown username costs the same as for a known one, and a revoked session lands on the login page.
- Since 0.2.13, a failed or used-up sign-in link redirects to the login page instead of answering 401. It still sets no session.

### Upgrading an existing deployment

Back up the volume first; some upgrades rewrite files on it once and cannot be undone:

- A project's `.project_config.toml` is rewritten on its first read when it stores a model `client_type` the new model layer no longer accepts, or a base URL or key that the rows of a group share (moved to the group's `[providers.<id>]`).
- The data root's `plugins.json` is no longer read; each Project asks for its plugins again on the Plugins page.
- Tickets still in the old `# Ticket:` header format are reported as invalid.
- CLI session commands moved under `penguin session` (`ls`, `log`, `input`).

Verified locally with the template's Dockerfile and entrypoint: a 0.2.11 volume with a project and a file in it upgraded in place, the generated admin password still signed in and a wrong one got 401, the project and its file were there, the server ran as uid 1000, routes answered 401 without a session, and the session cookie stayed `HttpOnly; Secure; SameSite=Lax` behind an HTTPS proxy. Rotating `PENGUIN_SEED_ADMIN_PASSWORD` while the password is still the generated one still prints a one-time claim link and keeps the old password valid. A fresh 0.2.16 deploy creates the admin account on first boot and prints no claim link, and the container still refuses to start without the variable.
