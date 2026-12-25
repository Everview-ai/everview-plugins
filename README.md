# Everview plugins

Ever, Everview's agent, for Claude Code and Codex (version 0.15.1). You need an Everview account; the plugin signs
you in to Everview the first time it runs.

## Claude Code

```sh
claude plugin marketplace add Everview-ai/everview-plugins
claude plugin install everview@everview
```

Then run `/ever` in a session and pick a mode: Remote agent, Forge or Forge-light.

**Update:**

```sh
claude plugin marketplace update everview
claude plugin update everview@everview
```

then restart Claude Code. If you also enabled Everview as a connector on claude.ai, disable "claude.ai ever" in `/mcp`
in Claude Code, so the plugin's own Everview server is used.

## Codex

```sh
codex plugin marketplace add Everview-ai/everview-plugins
```

Then install `everview` from the `everview` marketplace in Codex's plugin directory and use the `work`
skill. To update, refresh the marketplace and reinstall `everview`.

---

This repository is generated from Everview's private source on each release; changes made here are overwritten.
