![Hermes Agent by Nous Research](https://web-assets.nousresearch.com/nousnet-web/img/hermes-og-image-blue.62cadc1481af4bbe.png)

# Deploy and Host Hermes Agent

Hermes Agent is the open-source, self-improving AI agent built by Nous Research. This Railway template runs its official Docker image as an always-on worker, connects it to Telegram, Discord, Slack, or the Hermes Mobile app, and preserves configuration, conversations, skills, schedules, and memory across redeployments on a persistent volume.

## About Hosting Hermes Agent

Hosting Hermes Agent on Railway gives you a persistent messaging gateway without maintaining a VPS or Docker host. The template mounts a volume at `/data`, keeps Hermes state under `/data/.hermes`, and starts `hermes gateway` automatically. Configure one supported inference provider through Railway Variables, then add a messaging platform with your user ID in its allowlist, or connect the Hermes Mobile app. New deployments use the official `nousresearch/hermes-agent` image, with the version controlled by `HERMES_IMAGE_VERSION`. Railway handles deployment, restarts, logs, secrets, and SSH access while Hermes retains its configuration and learned state between container replacements.

## Common Use Cases

- Running a persistent personal AI agent through Telegram, Discord, Slack, or the Hermes Mobile app
- Scheduling unattended research, monitoring, reports, and recurring workflows
- Using a cloud-based Hermes agent with durable memory, skills, and remote terminal access

## Dependencies for Hermes Agent

- A Railway worker service with a persistent volume mounted at `/data`
- One inference provider, and a messaging platform or the Hermes Mobile app, supported by [Hermes Agent](https://hermes-agent.nousresearch.com/docs)
- Platform credentials and an allowlist configured through [Railway Variables](https://docs.railway.com/guides/variables)

### Implementation Details

The default setup uses OpenRouter and Telegram:

```env
OPENROUTER_API_KEY=""
TELEGRAM_BOT_TOKEN=""
TELEGRAM_ALLOWED_USERS=""
```

For other providers, platforms, and configuration options, use the [official Hermes Agent documentation](https://hermes-agent.nousresearch.com/docs). Allowlist values are comma-separated IDs without brackets or quoted arrays.

New deployments use the official image and default to:

```env
HERMES_IMAGE_VERSION=latest
```

Set `HERMES_IMAGE_VERSION` to `latest`, `main`, or a published release tag such as `v1.0.8`. Use a release tag for reproducible deployments.

`HERMES_GIT_REF` is deprecated but remains available for existing deployments. Any non-empty value takes precedence over `HERMES_IMAGE_VERSION` and builds directly from a Git tag, branch, or commit SHA. This legacy path can encounter GitHub `429 Too Many Requests` errors during uncached Railway builds. Remove `HERMES_GIT_REF` and use `HERMES_IMAGE_VERSION` to avoid cloning Hermes during deployment.

### Connect Hermes Mobile

The [Hermes Mobile](https://hermesagent.com/mobile) app connects to the Hermes gateway over HTTPS. Public access is off until you add a domain.

Hermes Mobile needs a recent Hermes image. Keep `HERMES_IMAGE_VERSION` at `latest`, or pin `v1.0.8` or newer; older tags have no gateway Webapp and ignore these settings.

In Railway, open the service **Settings → Networking**, generate a domain with target port `9120`, and redeploy.

Then, in the app (the numbers match the image):

1. Tap **Connect Self-Hosted Server**.
2. Copy the value of `RAILWAY_PUBLIC_DOMAIN` from Railway **Variables** into **Address**, with `https://` in front.
3. Select **Token**.
4. Copy the value of `HERMES_DASHBOARD_SESSION_TOKEN` from Railway **Variables** into **Session token** with no changes, then tap **Connect**.

![Hermes Mobile connection steps 1 to 4](https://raw.githubusercontent.com/lovexbytes/hermes-railway-template/main/docs/mobile/connect-steps.jpg)

The token gives full control of your agent. Keep it secret, change the variable and redeploy to rotate it, and remove the domain to close public access. For sign-in with a Nous account instead of a token, see [Webapp Authentication](https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/user-guide/features/webapp-auth.md).

Do not run `hermes update` inside the container. Update `HERMES_IMAGE_VERSION`, redeploy, and run `hermes config migrate` through [Railway SSH](https://docs.railway.com/cli/ssh) when required by the release.

## Why Deploy Hermes Agent on Railway?

Railway is a singular platform to deploy your infrastructure stack. Railway will host your infrastructure so you don't have to deal with configuration, while allowing you to vertically and horizontally scale it.

By deploying Hermes Agent on Railway, you are one step closer to supporting a complete full-stack application with minimal burden. Host your servers, databases, AI agents, and more on Railway.

