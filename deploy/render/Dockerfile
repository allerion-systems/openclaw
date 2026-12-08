# Allerion OpenClaw gateway for Render.
# Runs the official prebuilt image (no source build) pinned to a stable release.
# Checked against ghcr.io/openclaw/openclaw tags on 2026-12-08: 2026.12.5 is the latest stable.
FROM ghcr.io/openclaw/openclaw:2026.12.5-slim

# Seed config: default model routes through OpenRouter. Key comes from the
# OPENROUTER_API_KEY env var set in the Render dashboard, never from this repo.
COPY --chown=node:node openclaw.json /home/node/.openclaw/openclaw.json

# Same start command as the official Render blueprint (render.yaml upstream).
CMD ["node", "openclaw.mjs", "gateway", "--allow-unconfigured"]
