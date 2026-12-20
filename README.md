# Hermes Agent Railway Template

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-railway-template?referralCode=uTN7AS&utm_medium=integration&utm_source=template&utm_campaign=generic)

Deploy [Hermes Agent](https://github.com/NousResearch/hermes-agent) to Railway as a worker service with persistent state under `/data`.

## Deploy

1. Click **Deploy on Railway**.
2. Optional: configure Telegram, Discord, or Slack in Railway Variables with `TELEGRAM_BOT_TOKEN`, `DISCORD_BOT_TOKEN`, or both `SLACK_BOT_TOKEN` and `SLACK_APP_TOKEN`. The container exits at boot only when one Slack token is set without the other. Without a messaging platform, use the [Hermes Mobile app](#hermes-mobile). Provider variables are optional.
3. If you configured a platform, add your user ID to its allowlist.
4. Deploy. If using Hermes OAuth, complete the provider login through Railway SSH, then send your bot a message.

The template starts `hermes gateway`, stores Hermes state in `/data/.hermes`, and uses `/data/workspace` as the default terminal working directory.

## Environment variables

The OpenRouter and Telegram setup is optional:

```env
OPENROUTER_API_KEY=""
TELEGRAM_BOT_TOKEN=""
TELEGRAM_ALLOWED_USERS=""
```

Allowlist values are comma-separated IDs without brackets or quoted arrays:

```env
TELEGRAM_ALLOWED_USERS=123456789,987654321
```

You can use other inference providers supported by Hermes, and add other messaging platforms next to Telegram, Discord, or Slack. See the [official Hermes repository](https://github.com/NousResearch/hermes-agent) for the current configuration options and environment variables; this template does not duplicate the upstream reference.

OpenAI Codex subscribers can deploy with `TELEGRAM_BOT_TOKEN` (and their allowlist) but no provider API key. After deployment, use Railway SSH to run `hermes model` and select **ChatGPT** or **Codex Subscription (Hermes OAuth)**, then message the bot. Complete this login in the deployed persistent `HERMES_HOME` (`/data/.hermes` by default), not on your local machine.

Template-specific variables:

- `HERMES_IMAGE_VERSION` — Docker image tag from the fixed `nousresearch/hermes-agent` repository. Defaults to `latest`. Valid examples include `latest`, `main`, and published release tags such as `v1.0.8`. A branch or commit SHA works only if upstream published a Docker image with that exact tag.
- `HERMES_GIT_REF` — deprecated source-build compatibility option. Any non-empty value takes precedence over `HERMES_IMAGE_VERSION` and may be a Git tag, branch, or commit SHA.
- `AGENT_CACHE_MEMORY_HIGH_MB` — optional positive integer mapped to `agent.agent_cache.memory_high_mb` before startup.

For reproducible deployments, use a published release tag rather than mutable `latest` or `main`:

```env
HERMES_IMAGE_VERSION=v1.0.8
```

### Deprecated source-build compatibility

Existing deployments with `HERMES_GIT_REF` continue to build Hermes directly from that Git ref. To switch to the official image, remove or empty `HERMES_GIT_REF`, set `HERMES_IMAGE_VERSION`, and redeploy.

This compatibility path is deprecated, is not maintained against new Hermes releases, and will not receive compatibility updates. If you pin `HERMES_GIT_REF`, expect build or runtime problems as upstream dependencies and packaging change over time. New and existing deployments should use a published `HERMES_IMAGE_VERSION` instead.

Legacy source builds fetch GitHub during uncached Railway builds and may fail with `429 Too Many Requests` when GitHub rate-limits build traffic. Retrying immediately may hit the same limit. Prefer the official-image path to avoid cloning Hermes during the build.

## Hermes Mobile

The [Hermes Mobile](https://hermesagent.com/mobile) and Hermes Desktop apps connect to the gateway Webapp on port `9120`. The Webapp stays off until the service has a public domain, so a deployment without a domain exposes nothing.

Hermes Mobile needs a recent Hermes image. Keep `HERMES_IMAGE_VERSION` at `latest`, or pin `v1.0.8` or newer; older tags have no gateway Webapp and ignore these settings.

1. Check that `HERMES_DASHBOARD_SESSION_TOKEN` is set in Railway Variables. New deployments from the template get a generated value. For an older deployment, add a long random value yourself, for example from `openssl rand -hex 32`.
2. In the service **Settings → Networking**, generate a domain with target port `9120`, then redeploy.

Then, in the app (the numbers match the image):

1. Tap **Connect Self-Hosted Server**.
2. Copy the value of `RAILWAY_PUBLIC_DOMAIN` from Railway **Variables** into **Address**, with `https://` in front.
3. Select **Token**.
4. Copy the value of `HERMES_DASHBOARD_SESSION_TOKEN` from Railway **Variables** into **Session token** with no changes, then tap **Connect**.

![Hermes Mobile connection steps](docs/mobile/connect-steps.jpg)

At boot, when `RAILWAY_PUBLIC_DOMAIN` is set, the entrypoint sets `webapp.enabled`, `webapp.host: 0.0.0.0`, and `webapp.public_url` to that domain. Hermes refuses to serve the Webapp without a sign-in provider, so a domain without the token gives no access.

Security notes:

- The token gives full control of the agent, including its terminal and the provider keys in the environment. Treat it like a password.
- To rotate it, change the variable and redeploy. To close public access, remove the domain.
- Do not use `HERMES_DASHBOARD_BASIC_AUTH_*` (username and password) on a public domain; upstream discourages it for internet-facing hosts.
- For sign-in with a Nous account instead of a static token, see upstream [Webapp Authentication](https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/user-guide/features/webapp-auth.md). This template does not set `dashboard.trusted_proxies`, and that path is not tested on Railway.

## Updating Hermes

Do not run `hermes update` inside the deployed container. Container changes do not survive a Railway redeploy and can leave persisted configuration ahead of the image version.

Instead:

1. Change `HERMES_IMAGE_VERSION` in Railway Variables.
2. Redeploy.
3. If required by the release, run `hermes config migrate` through Railway SSH.

## Railway SSH

Use Railway SSH to inspect Hermes or run commands manually:

```bash
hermes status
hermes config
hermes model
hermes pairing list
```

## Troubleshooting

- **Bot does not respond:** verify the platform token, allowlist, and gateway logs.
- **`401 Missing Authentication header`:** verify the selected inference provider and its API key.
- **State disappears after redeploy:** verify the Railway volume is mounted at `/data`.
- **Legacy build fails with GitHub 429:** remove `HERMES_GIT_REF` and use `HERMES_IMAGE_VERSION`.

## Railway Infrastructure as Code

Railway configuration lives in `.railway/railway.ts`. After linking this repository to the intended Railway project and environment:

```bash
npm install
npm run railway:plan
npm run railway:apply
```

Review the plan before applying it.

## Local build

```bash
# Official image

docker build \
  --build-arg HERMES_IMAGE_VERSION=v1.0.8 \
  -t hermes-railway-template .

# Deprecated source build

docker build \
  --build-arg HERMES_GIT_REF=v2026.8.31 \
  -t hermes-railway-template:legacy .
```
