# Salon — plugins for Claude and ChatGPT

Run your beauty salon on the **SALON platform** from Claude or ChatGPT through the Salon connector
(`https://mcp.salon.now/mcp`). One repository, one folder per platform:

- **[`claude/`](claude/)** — the Claude plugin: the connector and the shared `salon-operations`
  skill. This is the folder the Anthropic directory reads. See [`claude/README.md`](claude/README.md).
- **[`openai/`](openai/)** — the ChatGPT plugin manifest, MCP configuration, assets and skill
  dependency metadata.

## The OpenAI package

`openai/build-zip.sh` builds `dist/salon-openai-<version>.zip` from OpenAI's `plugin.json`
(listing, review test cases and publication fields under `extensions.com.openai`), `mcp.json`
(one remote server, OAuth with dynamic client registration), `assets/`, the repository licence
and notice, and the shared skill from `claude/skills/`. Only the ZIP receives `openai/agents/openai.yaml`
at `skills/salon-operations/agents/openai.yaml`. The skill itself is maintained in one place.

The script refuses to build if the two manifests disagree on the version. Both manifests and
the connector's `CONNECTOR_VERSION` share one public version and are bumped together. The demo
video URL is in `review.demo_recording_url`. Reviewer credentials go in OpenAI's dashboard,
never in the ZIP.

Support: **soporte@salon.now**. Licensed under the Apache License, Version 2.0 — see `LICENSE`;
the SALON and SALON NOW names are not licensed with the plugins (see `NOTICE`).
