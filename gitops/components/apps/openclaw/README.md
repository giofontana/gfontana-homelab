# OpenClaw

[OpenClaw](https://github.com/openclaw/openclaw) AI assistant gateway. The base is adapted from upstream's
`scripts/k8s/manifests`, with these OpenShift changes:

- `openclaw` ServiceAccount bound to the `nonroot-v2` SCC (the image runs as UID 1000)
- Edge-terminated Route in front of the gateway (port 18789), using the default wildcard ingress cert
- Gateway bound to `lan` so the router can reach it; token auth stays enabled

Layout:

- `base/`: Deployment, PVC, Service, Route, ServiceAccount
- `config/`: Kustomize component with the config shared by every cluster: the `openclaw-config` ConfigMap
  (`agents.json5`, `models.json5`, `mcp.json5`, workspace seeds) and the required Home Assistant and local LLM env
  vars
- `gitops/clusters/<cluster>/apps/openclaw/`: the cluster overlay. It adds `openclaw.json` to the ConfigMap
  (`patch-openclaw-json.yaml`, which carries the Control UI origin), the Route host, and the `openclaw-secrets`
  ExternalSecret for that cluster's Vault

OpenClaw runs on flanders only. Its PVC uses `truenas-iscsi` instead of the default storage class.

## Prerequisites

Store the secrets in the cluster's Vault before syncing (property names are the env var names):

```bash
vault kv put secret/openclaw/secrets \
  OPENCLAW_GATEWAY_TOKEN="$(openssl rand -hex 32)" \
  ANTHROPIC_API_KEY="..."
```

`OPENCLAW_GATEWAY_TOKEN` is required. `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY` and
`OPENROUTER_API_KEY` are optional; add whichever providers you use.

`HA_MCP_URL` (the Home Assistant MCP endpoint, `https://<ha-host>/api/mcp`) and `HA_TOKEN` (a Home Assistant
long-lived access token) configure the `homeassistant` MCP server in `config/configmap.yaml` (`mcp.json5`). Both live in
Vault so the endpoint stays out of git. `config/patch-ha-env.yaml` makes them required: an unset
`HA_MCP_URL` would make `openclaw.json` invalid, so the container refuses to start until both keys exist:

```bash
vault kv patch secret/openclaw/secrets HA_MCP_URL="https://<ha-host>/api/mcp" HA_TOKEN="..."
```

`LOCAL_LLM_BASE_URL`, `LOCAL_LLM_MODEL` and `LOCAL_LLM_API_KEY` configure the default model. They are also required,
see [Local LLM](#local-llm).

## Changing the config

The config is split between the PVC and git:

| What | Owner | How changes apply |
| --- | --- | --- |
| `agents.json5` (agents, per-agent tools, default model), `models.json5` (model providers) and `mcp.json5` (MCP servers) | Git | Mounted read-only at `/config-git` and pulled into `openclaw.json` with `$include`. Edit the ConfigMap, then `oc rollout restart -n openclaw deploy/openclaw` |
| Everything else in `openclaw.json` (gateway, channels, ...) | PVC | Seeded once; change it through OpenClaw (CLI, Control UI) |
| Agent workspace files (`AGENTS.md`, `<agent-id>__<FILE>` keys) | PVC | Seeded once into `workspace/` or `workspace-<agent-id>/` |

Because the git-owned sections are read-only, OpenClaw refuses to write to them (`openclaw mcp add`,
`agents add`, the Control UI MCP editor) and leaves `openclaw.json` untouched. Change agents and MCP servers
through a PR instead.

To reapply a seed-only file, delete the persisted copy and restart:

```bash
oc exec -n openclaw deploy/openclaw -- rm /home/node/.openclaw/openclaw.json
oc rollout restart -n openclaw deploy/openclaw
```

## Agents

- `default`: general assistant; Home Assistant tools are denied
- `home-assistant`: talks to Home Assistant through the `homeassistant` MCP server; shell tools are denied so it
  cannot read `HA_TOKEN` from its environment

To add an agent, add it to `agents.json5` and seed its workspace with `<agent-id>__<FILE>` keys in the
ConfigMap (`AGENTS.md`, `IDENTITY.md`, `SOUL.md`, ...). When a seeded `IDENTITY.md`, `SOUL.md` or `USER.md`
differs from OpenClaw's template, OpenClaw treats setup as complete and skips the `BOOTSTRAP.md` first-run
"who am I?" conversation.

Seeds only fill in missing files. To apply a changed seed to an existing workspace, delete that file and restart:

```bash
oc exec -n openclaw deploy/openclaw -- rm /home/node/.openclaw/workspace-<agent-id>/SOUL.md
oc rollout restart -n openclaw deploy/openclaw
```

## Private workspace files (Vault)

Workspace files that must not be public, such as a `TOOLS.md` with device names, live in Vault instead of git.
Each property of `secret/openclaw/workspace` is one file, named `<agent-id>__<FILE>`. The
`openclaw-workspace` ExternalSecret (`config/openclaw-workspace-vault.yaml`) syncs them into a Secret, and the
init container copies them into `~/.openclaw/workspace-<agent-id>/` on **every start**, overwriting the
workspace copy. Vault is the source of truth, so edits made in the workspace are lost on restart.

```bash
vault kv patch secret/openclaw/workspace home-assistant__TOOLS.md=@TOOLS.md
oc rollout restart -n openclaw deploy/openclaw
```

In the Vault UI, use the key/value view (not JSON mode) and paste the file as the value; newlines are kept.
Store it in flanders' Vault. Without the path, the pod
still starts (the Secret volume is optional), but the ExternalSecret reports a sync error. ESO refreshes hourly;
force a sync with `oc annotate externalsecrets.external-secrets.io -n openclaw openclaw-workspace force-sync=$(date +%s) --overwrite`.

## Local LLM

The default model for every agent is a self-hosted OpenAI-compatible server (vLLM, llama.cpp, LM Studio, LiteLLM,
...), registered as the `local` provider in `models.json5`. `agents.json5` sets `local/<model>` as primary and
`anthropic/claude-haiku-4-5` as fallback, which only works while `ANTHROPIC_API_KEY` is in Vault. TTS stays on Gemini.

The endpoint, model ID and token all come from Vault. `config/patch-llm-env.yaml` makes them required, so the
container refuses to start until all three keys exist:

```bash
vault kv patch secret/openclaw/secrets \
  LOCAL_LLM_BASE_URL="http://<llm-host>:8000/v1" \
  LOCAL_LLM_MODEL="<model id as the server names it>" \
  LOCAL_LLM_API_KEY="..."
```

`LOCAL_LLM_BASE_URL` must include `/v1`. If the server doesn't check tokens, set `LOCAL_LLM_API_KEY` to any
placeholder. After changing a value, force an ESO sync and restart:

```bash
oc annotate externalsecrets.external-secrets.io -n openclaw openclaw-secrets force-sync=$(date +%s) --overwrite
oc rollout restart -n openclaw deploy/openclaw
```

`openclaw.json` pulls `models.json5` in with `"models": { "$include": "/config-git/models.json5" }`. A PVC copy
seeded before that line existed needs it added by hand (or a reseed, see above). Check the result with:

```bash
oc exec -n openclaw deploy/openclaw -- openclaw models list --provider local
```

## Home Assistant MCP

The `homeassistant` MCP server connects to Home Assistant's MCP Server integration at `HA_MCP_URL`
(Streamable HTTP, bearer token from `HA_TOKEN`). In Home Assistant, add the
**Model Context Protocol Server** integration and expose only the entities the agent should see
(Settings → Voice assistants → Expose).

Check the connection and the tools it provides:

```bash
oc exec -n openclaw deploy/openclaw -- openclaw mcp probe homeassistant
```

## Telegram

flanders runs a Telegram bot that talks to the `home-assistant` agent (Jarvis). Telegram allows only one poller
per bot token, so it must not run anywhere else with the same token. The config lives in the flanders overlay:

- `patch-telegram-config.yaml`: `channels.json5` (DMs only from the owner's numeric Telegram user ID, groups
  disabled) and `bindings.json5` (route Telegram to `home-assistant`), pulled in with `$include`
- `patch-telegram-env.yaml`: required `TELEGRAM_BOT_TOKEN` and `TELEGRAM_OWNER_ID` from Vault

Create the bot with @BotFather (`/newbot`), then store both values in flanders' Vault:

```bash
vault kv patch secret/openclaw/secrets TELEGRAM_BOT_TOKEN="123:abc" TELEGRAM_OWNER_ID="<your numeric user id>"
```

To find your user ID without a third-party bot, send the bot a message and read `message.from.id` from
`https://api.telegram.org/bot<token>/getUpdates` (before the gateway starts polling).

## ffmpeg

The upstream image has no ffmpeg, and OpenClaw only runs `ffmpeg`/`ffprobe` from trusted system directories
(`/usr/bin`, `/bin`, ..., `/snap/bin`), never from `PATH`. On every pod start, the `install-ffmpeg` init container
downloads them from [BtbN's FFmpeg builds](https://github.com/BtbN/FFmpeg-Builds/releases) (8.1 branch, linked from
ffmpeg.org) into the `additional-bins` emptyDir, which the gateway mounts read-only at `/snap/bin`. A failed
download doesn't block startup. Check it with:

```bash
oc exec -n openclaw deploy/openclaw -- /snap/bin/ffmpeg -version
```

## Upgrading

Bump the pinned image tag in `base/deployment.yaml`.
