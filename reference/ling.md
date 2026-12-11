---
title: "Ant Ling adapter reference"
description: "Ant Ling adapter reference \u2014 source-backed ArtemisKit guide, synced from the core repository."
editUrl: "https://github.com/code-sensei/artemiskit/blob/main/packages/adapters/ling/README.md"
---

> Source: [core repository guide](https://github.com/code-sensei/artemiskit/blob/0696ef0550cfd051b07ae684d6701794e819c56e/packages/adapters/ling/README.md), snapshot `0696ef0550cf`. Synced 2026-12-11. Package versions are independent of milestone labels.


Native ArtemisKit adapter for Ant Ling's OpenAI-compatible Studio API.

Set `LING_API_KEY` and use `provider: ling` with `Ling-3.0-flash` or `Ling-3.0-tiny`. The default endpoint is `https://api.ant-ling.com/v1`.

Flash supports the Ling `thinking`, search, JSON, streaming, and tool-call request fields. ArtemisKit CLI tool loops execute only declared static fixtures; use the SDK's explicit `toolExecutor` for real tools.

Run the public examples with `examples/11-ling-api/`. Live calls require explicit opt-in through `LING_LIVE_TESTS=1`.
