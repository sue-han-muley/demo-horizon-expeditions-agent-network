# Local `exchange.json` setup

`exchange.json` in each module holds organization IDs, dependency coordinates, and deployment defaults (OAuth, API keys, MCP URLs, Bedrock runtime URLs). **Do not commit real `exchange.json` files**—they are listed in `.gitignore`.

## First-time setup

For each folder that contains `exchange.json.example`, copy it to `exchange.json` and replace every placeholder:

| Module | Copy command |
|--------|----------------|
| Assistant network | `cp horizon-assistant-network/exchange.json.example horizon-assistant-network/exchange.json` |
| Agents | `cp horizon-agents/exchange.json.example horizon-agents/exchange.json` |
| MCP servers | `cp horizon-mcp-servers/exchange.json.example horizon-mcp-servers/exchange.json` |
| LLM | `cp horizon-llm/exchange.json.example horizon-llm/exchange.json` |

## Placeholders

- **`YOUR_ORGANIZATION_GUID`** — Your Anypoint / Exchange organization ID (UUID). Use the same value for `organizationId`, `groupId`, and each dependency `groupId` where your assets are published.
- **`YOUR_SCHEMA_PACKAGING_ORG_GUID`** — Organization ID for schemas such as PII detectors, credential injection, and message logging (may differ from your main org).
- **`horizon-agents`**: `YOUR_OAUTH_*`, Cognito token URL, and Bedrock Agent Core `cardUrl` values per agent.
- **`horizon-mcp-servers`**: HTTPS base URLs for each deployed MCP endpoint.
- **`horizon-llm`**: `YOUR_OPENAI_API_KEY`.

Adjust `version` / `assetId` entries in dependencies if your Exchange versions differ from the examples.

## If secrets were ever committed

Rotate any exposed credentials (OAuth client, OpenAI key, etc.) and remove `exchange.json` from Git history or run `git rm --cached` on those paths before pushing, in addition to relying on `.gitignore`.
