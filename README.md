# Horizon

> **Demo only.** This repository is for **demonstration and learning**—not production use. Do not rely on it for security, compliance, availability, or operational guarantees.

Horizon is a **MuleSoft agent broker** setup for the Horizon Assistant: a cruise-experience assistant that orchestrates agents, LLMs, and MCP tools (dining, reservations, spa, scheduling, payments, inventory, location, housekeeping, and more). Networks are defined in `agent-network.yaml`; runtime wiring uses Anypoint Exchange metadata in `exchange.json`.

## Repository layout

| Directory | Role |
|-----------|------|
| `horizon-assistant-network` | Top-level assistant network and broker Mule application |
| `horizon-agents` | Agent network metadata (OAuth, Bedrock Agent Core card URLs, agent dependencies) |
| `horizon-mcp-servers` | MCP tool network (deployed MCP HTTPS endpoints) |
| `horizon-llm` | LLM network (e.g. OpenAI) |

Each module contains an `agent-network.yaml` and relies on a local `exchange.json` for organization IDs, dependency versions, and default variable values.

## Prerequisites

- **Anypoint Platform** access and assets published to Exchange that match the dependency `assetId` / `version` entries you use
- **Mule 4** tooling suitable for your workflow (for example Anypoint Studio or Maven-based builds for the broker app in `horizon-assistant-network`)
- Deployed **MCP** endpoints and **Bedrock Agent Core** runtimes if you use the defaults described in your `exchange.json`

## Local configuration

`exchange.json` is **ignored by Git** because it can contain organization UUIDs, OAuth client secrets, API keys, and environment-specific URLs.

1. Copy the example file in each module you use:

   ```bash
   cp horizon-assistant-network/exchange.json.example horizon-assistant-network/exchange.json
   cp horizon-agents/exchange.json.example horizon-agents/exchange.json
   cp horizon-mcp-servers/exchange.json.example horizon-mcp-servers/exchange.json
   cp horizon-llm/exchange.json.example horizon-llm/exchange.json
   ```

2. Replace every placeholder (organization GUIDs, OAuth settings, MCP base URLs, Bedrock card URLs, OpenAI key, and so on).

See **[EXCHANGE-CONFIG.md](./EXCHANGE-CONFIG.md)** for a full placeholder reference and hygiene notes if credentials were ever committed.

## Build artifacts

The `target/` directory is **ignored**; it contains generated Mule build output and packaged assets. Regenerate it with your usual Mule/Maven commands after cloning.