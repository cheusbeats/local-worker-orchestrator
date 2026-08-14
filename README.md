# Local Worker Orchestrator

Host-agnostic skill for delegating coding tasks to local Ornith MCP workers while the current model remains responsible for architecture, verification, and integration.

## Prerequisite

The host must already have access to the `local-workers` MCP server with these tools:

- `ornith_worker` — lightweight bounded worker for small deterministic or mechanical tasks
- `ornith35_worker` — bounded 35B worker for medium implementations and proven-pattern transfer

The host selects the smallest suitable worker; neither worker is universally primary.

Installing this repository installs the orchestration instructions. It does not install or configure the MCP server.

## Install with `npx`

Install the skill into the current project:

```bash
npx skills add cheusbeats/local-worker-orchestrator \
  --skill local-worker-orchestrator
```

Or use the full GitHub URL:

```bash
npx skills add https://github.com/cheusbeats/local-worker-orchestrator \
  --skill local-worker-orchestrator
```

For Codex in a non-interactive environment:

```bash
npx skills add cheusbeats/local-worker-orchestrator \
  --skill local-worker-orchestrator \
  --agent codex \
  --yes
```

## Use

Ask the host model:

```text
Use the local-worker-orchestrator skill for this task.
```

## Structure

```text
skills/local-worker-orchestrator/
├── SKILL.md
└── agents/
    └── openai.yaml
```

## License

MIT. See [LICENSE](LICENSE).
