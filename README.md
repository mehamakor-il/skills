# Mehamakor developer resources: API, MCP server and agent skill

[Mehamakor](https://mehamakor.co.il) is a Hebrew directory of local food businesses in Israel: bakeries, farms, home cooks with a license, shops, workshops and markets. Every business is approved by hand. This repository holds the agent skill. The links below are everything a developer or an AI agent needs.

## MCP server

- URL: `https://mehamakor.co.il/api/mcp` (Streamable HTTP, read-only, no login)
- Official MCP Registry: `il.co.mehamakor/mehamakor`
- Docs: https://mehamakor.co.il/mcp
- Tools: search businesses, events, workshops and experiences, group buys, surprise bags, recipes, and a business's order menu.

To add it to Claude, go to Settings → Connectors → Add custom connector and paste the URL above.

## REST API

- OpenAPI 3.1: https://mehamakor.co.il/openapi.json (public catalog reads, no auth)
- Base URL: `https://mehamakor.co.il/api`

## For AI agents

- https://mehamakor.co.il/llms.txt
- Markdown of any page: add `.md` to its URL, or send `Accept: text/markdown`.
- Agent skill index: https://mehamakor.co.il/.well-known/agent-skills/index.json

## Agent skill

```
npx skills add mehamakor-il/skills
```

The skill is in `skills/mehamakor/SKILL.md` and is the same file the site serves.

## Contact

https://mehamakor.co.il/contact
