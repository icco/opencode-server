# OpenCode Server

Self-hosted [OpenCode V2](https://opencode.ai/v2/docs/) behind the [OpenChamber](https://docs.openchamber.dev/) web UI. The image `ghcr.io/icco/opencode-server:main` supports amd64 and arm64.

## Run

From this checkout, with Docker Compose and OpenSSL installed:

```sh
mkdir -p "$HOME/.ssh"
export OPENCODE_PASSWORD="$(openssl rand -hex 32)"
export OPENCHAMBER_UI_PASSWORD="$(openssl rand -hex 32)"
docker compose up -d
```

Open <http://localhost:3000> and sign in with `OPENCHAMBER_UI_PASSWORD`. Keep both passwords in your deployment's secret store and export them for later Compose commands; startup requires at least 32 characters for each. OpenChamber starts and supervises OpenCode inside the same container, on `127.0.0.1:4096` with `OPENCODE_PASSWORD`; OpenCode has no host port.

All state lives in the `/data` volume, and startup exits if `/data` is not a volume or bind mount. Bind mounts must be writable by UID/GID 1000. Compose also mounts the host's `~/.ssh` read-only; keys must be readable by UID 1000, and `known_hosts` must be maintained on the host.

| Path under `/data` | Contents |
| --- | --- |
| `.local/share/opencode/opencode.db` | Sessions and provider credentials |
| `.local/share/opencode/log/opencode.log` | OpenCode server log |
| `.local/state/opencode` | Service registration, locks, and quota budget counters |
| `.config/opencode`, `.config/gh` | Global `AGENTS.md` (replaced on each start), GitHub CLI login |
| `.config/openchamber` | OpenChamber settings, passkeys, login secret, and agent memory (`memory.json`, `projects/*/memory.json`) |
| `.claude`, `.claude.json` | Claude Code login, settings, and Claude Agent transcripts |
| `workspace` | Repositories, worktrees, and OpenChamber chats in `workspace/.chats` |

Back up the whole volume. To restore, stop the container, replace the volume contents, and start them again. The servers keep files open or cached in memory, so deleting one from a running volume takes effect at the next restart.

Back up the volume before updating. OpenCode's [database migrations only go forward](https://github.com/anomalyco/opencode/releases/tag/v2.6.0), so returning to an older image means restoring that backup.

To update the image or apply changed environment variables:

```sh
docker compose pull
docker compose up -d --force-recreate --remove-orphans
```

`--remove-orphans` also removes the `openchamber` container left by images before OpenChamber managed OpenCode.

## Connect accounts

Connect providers in OpenCode or run:

```sh
docker compose exec opencode opencode auth login google --method key --server http://127.0.0.1:4096
docker compose exec opencode opencode auth login anthropic --method key --server http://127.0.0.1:4096
docker compose exec opencode opencode auth login openai --method key --server http://127.0.0.1:4096
docker compose exec -it opencode claude auth login
docker compose exec opencode opencode auth login claude-agent --method claude-login --server http://127.0.0.1:4096
```

- **Gemini:** enter a key or set `GOOGLE_GENERATIVE_AI_API_KEY`.
- **Anthropic:** enter a [Console API key](https://console.anthropic.com/settings/keys) or set `ANTHROPIC_API_KEY`.
- **OpenAI:** enter a [platform key](https://platform.openai.com/api-keys) or set `OPENAI_API_KEY`.
- **Recurse LLM:** set `RECURSE_API_KEY` to an `rcllm_` key for `recurse/default`.
- **Claude subscription:** `claude auth login` prints a URL; open it and paste the code back. Claude Code keeps the login in `/data/.claude/.credentials.json` and refreshes it. The next command connects the [Claude Agent provider](https://github.com/anomalyco/opencode/releases/tag/v2.2.3), which runs Claude Code with that login. Claude Code uses `ANTHROPIC_API_KEY` instead of the login whenever that variable is set, so give the Anthropic key to `providers.anthropic.settings.apiKey` rather than the environment.
- **Git access:** set `GH_TOKEN` or run `docker compose exec opencode gh auth login --hostname github.com --git-protocol https --web`; stored credentials persist in `/data/.config/gh`. `GH_TOKEN` also authenticates pnpm to `@icco` packages on GitHub Packages via [`config/npmrc`](config/npmrc).
- **WakaTime:** put your API key in `/data/.wakatime.cfg`, owned by `1000:1000` with mode `600`, using the [plugin's configuration format](https://github.com/angristan/opencode-wakatime#prerequisites).

## Budgets and fallback

Build defaults to `claude-agent/opus`, Opus on your Claude subscription. On its own, a spent subscription stops Build until you pick another model. To fall back automatically, point Claude Agent at the LiteLLM proxy root with `providers.claude-agent.settings.baseURL`, and send the proxy key as `providers.claude-agent.headers.x-litellm-api-key: Bearer <key>`. LiteLLM [forwards the subscription login](https://docs.litellm.ai/docs/tutorials/claude_code_max_subscription) to `anthropic/` deployments, so the proxy's fallbacks take over on a 429.

The general and explore subagents use `claude-agent/opus`, like Build. The title and compaction agents use `openai/fast-agent`, a [LiteLLM](https://docs.litellm.ai/) model group, so they need the `openai` provider's `baseURL` pointed at a LiteLLM proxy that defines it. Point the `anthropic` provider at the proxy too, and let the proxy choose the model behind `claude-opus-5-5` with [key-level router settings](https://docs.litellm.ai/docs/proxy/keys_teams_router_settings), so a spent provider is skipped before the call. `anthropic/auto` ("Auto (Jev)") is a proxy [complexity router](https://github.com/BerriAI/litellm/tree/main/litellm/router_strategy/complexity_router) that asks [Jev](https://jevai.org) which tier each new request needs. Keep each provider console's spend limit above the proxy's budget, so the proxy stops a provider before the console does.

`/quota` shows a $50 rolling 30-day row each for Anthropic, OpenAI, and Google, estimated from this server's requests with [models.dev](https://models.dev) prices. Claude Agent requests show no cost and are not counted. The rows come from [`config/quota-settings.jsonc`](config/quota-settings.jsonc), which each start copies to `/data/.config/opencode/opencode-quota/settings.jsonc`, replacing local edits.

## MCP integrations

Set the variables below before creating the container. For remote servers, open `/mcps`, select the server, and sign in when prompted; OAuth credentials persist in `/data`.

| Integration | Setup |
| --- | --- |
| [Context7](https://mcp.context7.com/mcp) | Remote library documentation. |
| [Foods](https://github.com/icco/foods) | Remote food, water and workout log at `https://foods.timeclimbers.com/mcp`; sign in with an allowlisted Google account. |
| [Glanced](https://github.com/icco/glanced-api#mcp) | Remote card server at `https://glanced.timeclimbers.com/mcp`; sign in with your Glanced account. Includes write tools. |
| [Gmail](https://developers.google.com/workspace/gmail/api/guides/configure-mcp-server) | Remote server at `https://gmailmcp.googleapis.com/mcp/v1` (Developer Preview). Create a Web application OAuth client with redirect URI `http://127.0.0.1:19876/callback` and set `GMAIL_MCP_CLIENT_ID` and `GMAIL_MCP_CLIENT_SECRET`; read and draft only, no send. The callback listener is on the container loopback, so after consent copy the failed `127.0.0.1:19876` URL from the browser and run `docker compose exec opencode curl -fsS "<url>"`. |
| [Google Cloud](https://docs.cloud.google.com/mcp/supported-products) | Remote BigQuery, Cloud Storage, Pub/Sub, Cloud Billing, IAM, and Cloud Monitoring servers for project `icco-cloud`, signed in with the Gmail OAuth client and callback. Enable each product's API in `icco-cloud` and grant yourself `roles/mcp.toolUser` there ([setup](https://docs.cloud.google.com/mcp/enable-disable-mcp-servers)). Read-only: Storage uses a read-only scope, Monitoring has no write tools, and the others allow only their `list`, `get`, `search`, and read-only SQL tools. |
| [Google Developer Knowledge](https://developers.google.com/knowledge/mcp) | Remote Google developer documentation search at `https://developerknowledge.googleapis.com/mcp`, signed in with the Gmail OAuth client; enable `developerknowledge.googleapis.com` in `icco-cloud`. |
| [Google Maps](https://developers.google.com/maps/ai/grounding-lite) | Remote places, routes, and weather at `https://mapstools.googleapis.com/mcp`, signed in with the Gmail OAuth client; enable `mapstools.googleapis.com` in `icco-cloud`. Billed per request after the monthly free tier. |
| [Grafana](https://github.com/grafana/mcp-grafana) | `GRAFANA_URL` and `GRAFANA_SERVICE_ACCOUNT_TOKEN`; bundled tools are read-only. |
| [Karakeep](https://docs.karakeep.app/integrations/mcp) | `KARAKEEP_API_KEY` and `KARAKEEP_API_ADDR` (defaults to `https://hoard.natwelch.com`); includes write tools. |
| [Lunch Money](https://github.com/akutishevsky/lunchmoney-mcp) | `LUNCHMONEY_API_TOKEN` from [developer settings](https://my.lunchmoney.app/developers); required to start its MCP server. |
| [Meet](https://github.com/Calnode/calnode#ai-native) | Remote Calnode scheduler at `https://meet.natwelch.com/mcp`; sign in with the Calnode owner account. Includes booking write tools. |
| [Notion](https://developers.notion.com/guides/mcp/overview) | Remote server at `https://mcp.notion.com/mcp`. |
| [Robinhood](https://robinhood.com/us/en/support/articles/onboarding-an-external-agent/) | Remote trading server at `https://agent.robinhood.com/mcp/trading`; complete account onboarding during sign-in. |

Check connections with:

```sh
docker compose exec opencode opencode api get /api/mcp --server http://127.0.0.1:4096
```

Grafana and Karakeep can connect before their credentials are validated; check a small read query too. Disable unused integrations with `disabled: true` in their `mcp.servers` entries; see [MCP configuration](https://opencode.ai/v2/docs/mcp-servers).

## Agents and configuration

- **Build** is the default agent and can use all configured tools except Google Cloud write tools. **General** can implement and test; **Explore** is read-only. Both subagents may use Context7 and Google Developer Knowledge but deny Glanced, Gmail, Google Cloud, Google Maps, Grafana, Lunch Money, Karakeep, Meet, Notion, Robinhood, and further delegation. Build and General ask before `rm` commands whose text contains `.config`, `.local`, `HOME`, `~`, or `/data/.`, or ends in `/data`. Tool permissions do not sandbox shell access.
- [Superpowers](https://github.com/obra/superpowers) supplies planning, debugging, testing, and review skills. The image also ships [`commit-push-pr`, `go-repo`, and `observability-graph`](skills/), with the graph renderer's dependencies preinstalled. [`AGENTS.md`](AGENTS.md) requires repository edits in `/data/workspace/.worktrees/<repository>/<task>`.
- [OpenChamber agent memory](https://docs.openchamber.dev/notes-todos-plans/#memory) keeps what agents learn across sessions, shown on the Memory tab of Project knowledge. The first start turns on Agent memory tool in Settings, General, OpenChamber Tools, and later starts keep your choice. [`AGENTS.md`](AGENTS.md) also sends durable facts about you to [Notion Memory](https://developers.notion.com/guides/mcp/overview) through the Notion MCP.
- [OpenCode Quota](https://github.com/slkiser/opencode-quota) provides `/quota` and `/quota_status`.
- Defaults and pinned plugins live in [`config/system.jsonc`](config/system.jsonc). The image converts it to `/etc/opencode/opencode.json`, which overrides matching settings in global and project `opencode.json(c)` files. Keeping the source file out of `opencode.json(c)` prevents OpenCode from auto-discovering this repository as a second project configuration. See the [V2 configuration guide](https://opencode.ai/v2/docs/config).
- Each startup copies the image's [`AGENTS.md`](AGENTS.md) to `/data/.config/opencode/AGENTS.md`, replacing local edits. Change instructions in this repository and rebuild.

To replace the image defaults, install dependencies, edit `config/system.jsonc`, run `node scripts/build-config.mjs runtime.json`, and mount the output read-only at `/etc/opencode/opencode.json`. Restart the container after replacing it.

## Hosting

Compose binds OpenChamber only to `127.0.0.1:3000`. Put an HTTPS reverse proxy in front for remote access, following [OpenChamber's reverse proxy guide](https://docs.openchamber.dev/reverse-proxy/). With Caddy:

```caddyfile
code.example.com {
	respond /health* 404
	reverse_proxy 127.0.0.1:3000 {
		flush_interval -1
	}
}
```

`/health` is unauthenticated and reports diagnostics, so keep it off the internet. OpenChamber runs in [enterprise mode](https://docs.openchamber.dev/security/#enterprise-mode), which disables the relay and untrusted extensions. [Resource Monitor](https://github.com/openchamber/openchamber-resource-monitor) is allowed in `/etc/openchamber/policy.json`; install it once from Settings, Extensions with that URL. Login is rate limited; add a passkey under Settings after first sign-in.

The container runs as UID 1000 with dropped capabilities and resource limits. Login grants code execution and access to stored credentials; this is a trusted-user service, not a multi-tenant sandbox.

## Development

The image includes Go, TypeScript, pnpm, go-task, golangci-lint, Claude Code, a JDK, the Google Cloud CLI (`gcloud`, `bq`), headless-capable Chromium (`CHROME_BIN`, `PUPPETEER_EXECUTABLE_PATH`, run without its sandbox), and shell tools. See [`Dockerfile`](Dockerfile) for pinned versions. Additional Go tools and pnpm global installs persist under `/data/go` and `/data/.local/share/pnpm`.

With the Node.js and pnpm versions pinned in `Dockerfile` and `package.json`:

```sh
pnpm install --frozen-lockfile --ignore-scripts --no-optional
pnpm test
docker build -t opencode-server .
bash scripts/smoke-test.sh opencode-server
```

Smoke tests require Docker, Bash, Node.js, curl, jq, OpenSSL, and `timeout`. They exercise the real server, authentication, plugins, permissions, MCP connections, and quota commands without model inference. CI runs both architectures before publishing `main` with provenance attestations.
