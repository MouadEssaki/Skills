# Skills

Plan, implement, test, report, and review. Skills are the procedures. Agents are the workers a workflow launches.

Pick one install. Installing the plugin and also copying the skills gives you every skill twice.

## Claude Code

```bash
claude plugin marketplace add mouad-essaki/skills
claude plugin install skills@mouad-essaki
```

This installs skills, agents, and any tools added later. Replace `mouad-essaki/skills` with the repo path if yours differs.

## Codex

```bash
codex plugin marketplace add mouad-essaki/skills
codex plugin add skills@mouad-essaki
```

## GitHub Copilot

```bash
copilot plugin marketplace add mouad-essaki/skills
copilot plugin install skills@mouad-essaki
```

Then, once, add to `~/.copilot/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "mouad-essaki": { "source": { "source": "github", "repo": "mouad-essaki/skills" }, "autoUpdate": true }
  }
}
```

In VS Code, run **Chat: Install Plugin From Source** and enter the repo URL.

## Cursor, Antigravity, and any other harness

```bash
npx skills add mouad-essaki/skills -a cursor
npx skills add mouad-essaki/skills -a antigravity
```

Omit `-a` to choose the harness. This copies skills only. Agents install with the plugin routes above.

To update a copied install, run `npx skills update`. Bump `version` in `.claude-plugin/plugin.json` and `marketplace.json` when plugin subscribers should update.

## Add something

- A skill: add `skills/<name>/SKILL.md`.
- An agent: add `agents/<name>.md`.
- A tool: add `.mcp.json` at the repo root. Plugin installs pick it up.
