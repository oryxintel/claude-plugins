# Oryx Intelligence plugins for Claude Code

The `oryxintel` marketplace: one place to install the Oryx Intelligence plugins.

| Plugin | What it does | Repo |
| --- | --- | --- |
| `oryxflow` | Stops your coding agent building on stale data, verifies its reruns, records what produced every result | [oryxflow-claude-plugin](https://github.com/oryxintel/oryxflow-claude-plugin) |
| `oryxllmeval` | Makes your agent prove a prompt, schema or model change is better before it ships | [oryxllmeval-claude-plugin](https://github.com/oryxintel/oryxllmeval-claude-plugin) |
| `oryxkb` | Gives any data agent your team's data knowledge (needs `pip install oryxkb`) | [oryxkb-claude-plugin](https://github.com/oryxintel/oryxkb-claude-plugin) |
| `oryxeval` | Agent market share for your data: where AI agents pick a competitor over your MCP server, why, and what to fix | [oryxeval-claude-plugin](https://github.com/oryxintel/oryxeval-claude-plugin) |

## Install

```
/plugin marketplace add https://github.com/oryxintel/claude-plugins.git
/plugin install oryxflow@oryxintel
/plugin install oryxllmeval@oryxintel
/plugin install oryxkb@oryxintel
/plugin install oryxeval@oryxintel
```

Pick **Install for you (user scope)** so a plugin works in every project. Install only the ones you need.

## Updates

Updates are pull-based: run `/plugin marketplace update oryxintel` (or turn on auto-update for this marketplace
under `/plugin`, Marketplaces). Each plugin ships a new version when its own repo bumps `plugin.json` `version`;
the changelogs are in the plugin repos.

Docs: <https://docs.oryxflow.dev>
