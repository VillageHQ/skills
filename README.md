# Village skills for Claude

Skills that let Claude run Village work for you. They use the Village connector, so add it first.

## village-outreach-project

Run a Village project in your own Claude. Give it one goal, like "find 20 seed investors for our climate startup". Claude plans the searches, screens the people it finds, saves your shortlist as a Village list, finds the warmest intro path to each person, and drafts a message for every one.

It stops for your yes twice: on the plan, and on the shortlist. It never sends anything. You send the messages yourself, or open the list in the Village app and add it to a project, which sends from your inbox with follow-ups.

Searches, intro paths and live profile fetches use Village credits.

## 1. Add the Village connector

In claude.ai or the Claude app: open [Settings > Connectors](https://claude.ai/settings/connectors), choose Add custom connector, paste `https://mcp.village.ai/mcp`, then choose Connect and sign in.

In Claude Code:

```
claude mcp add --transport http village https://mcp.village.ai/mcp
```

## 2. Add the skill

In claude.ai or the Claude app:

1. Open [Customize](https://claude.ai/customize) and go to Plugins.
2. Choose Add, then Add marketplace, then Add from a repository, and enter `VillageHQ/skills`.
3. Open Discover, pick village-outreach-project, and choose Add.

In Claude Code:

```
/plugin marketplace add VillageHQ/skills
/plugin install village-outreach-project@village
```

## 3. Start a project

Ask Claude something like: "Start a Village project: find 20 seed investors for our climate startup."

## Other agents (Hermes and any Agent Plugins host)

This repo is also a portable [Agent Plugin](https://agent-plugins.org): `plugin.json`, `mcp.json` (the Village MCP server) and `skills/`. In Hermes Agent, sign in to Village once after installing the plugin:

```
hermes mcp add village --url https://mcp.village.ai/mcp --auth oauth
```

## Gemini CLI

This repo is also a Gemini CLI extension (`gemini-extension.json`): it adds the Village MCP server and the skill.

```
gemini extensions install https://github.com/VillageHQ/skills
```

Then start `gemini` and run `/mcp auth village` once to sign in to Village.
