# Juuno Agent Skills and Plugin

Official Agent Skill and Plugin bundle for building, previewing, verifying, and publishing [Juuno](https://juuno.co) digital signage apps on **App SDK v6** (`contract 6.0`).

## Install

### Universal (Claude Code, Codex, Cursor, Windsurf, Gemini CLI, Antigravity)

```bash
npx skills add juuno-co/agent-skills
```

### Claude Code Plugin Marketplace (Skill + MCP servers together)

```text
/plugin marketplace add juuno-co/agent-skills
/plugin install juuno-app-builder
```

### Direct MCP endpoints

| Server | URL | Auth | Purpose |
| :--- | :--- | :--- | :--- |
| `juuno-docs` | `https://app.juuno.co/mcp/docs` | None | Read-only App SDK v6 guide, reference docs, resources, and prompts (Phase A). |
| `juuno` | `https://app.juuno.co/mcp` | OAuth 2.1 | Register apps, deploy releases, push developer previews, manage workspaces/screens (Phase B). |

## Contents

- `skills/juuno-app-builder/SKILL.md`: Lean progressive-disclosure playbook covering Phase A (local scaffold, verify, and live preview in `juuno-sim`) and Phase B (publish after sign-off).
- `skills/juuno-app-builder/references/`: Topic-split App SDK v6 documentation (`mental-model`, `manifest`, `player`, `settings`, `ui-components`, `vite-plugin`, `backend`, `deploy`).
- `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `plugin.json`, `.mcp.json`, `mcp.json`: Plugin and MCP manifests.
