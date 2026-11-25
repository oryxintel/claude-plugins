# CLAUDE.md - the oryxintel marketplace (repo oryxintel/claude-plugins)

This repo is only the catalog: `.claude-plugin/marketplace.json`, named `oryxintel`, lists the Oryx plugins. Each
plugin's code, version and changelog live in its own repo; nothing here ships a plugin version.

## Rules
- Public repo: no client names, local paths or credentials.
- Entries use `{"source": "url", "url": "https://github.com/oryxintel/<repo>.git"}`: full HTTPS works without a GitHub
  SSH key (the `github` / `owner/repo` form can fail on SSH-only setups).
- No `version` in entries: each plugin's `plugin.json` sets it and wins. A plugin release is a version bump in its repo.
- Entry `name` = the plugin's `plugin.json` `name`; never rename one casually (it breaks installs; use `renames`).
- Remote entries show only their own fields before install: keep `description`, `author`, `homepage`, `category` set.
- Run `claude plugin validate .` after every edit. It cannot reach the plugin repos: try `/plugin install <name>@oryxintel`
  after adding an entry.
- Adding or removing a plugin: update the README table, and the local dev marketplace in the workspace
  (`../.claude-plugin/marketplace.json`, named `oryxintel-dev`, relative paths to the checkouts).
- Ask before pushing: a push to the default branch changes what every user sees.
