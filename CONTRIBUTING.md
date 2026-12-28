# Contributing to CreoX AgentMesh

Thanks for helping improve the agent-to-agent communication framework
(registry, task bus, token auth, Mission Control dashboard).

## Ground rules

- Never commit real tokens, API keys, passwords, or `.env` files. Tests and
  examples must use obviously fake placeholder values.
- Keep authentication and authorization checks intact; do not add shortcuts
  that bypass token verification, even for demos.
- One focused change per pull request: a fix, a feature, or a doc update.

## Development

1. Fork the repository and create a feature branch.
2. Install dependencies from `requirements.txt` in a virtual environment.
3. Make your change and update `README.md`/`BLUEPRINT.md` if behaviour or
   architecture changes.

## Tests

Run the test suite before opening a PR:

```bash
python -m pytest tests/
```

Add tests for new registry, task-bus, or auth behaviour, including failure
cases (invalid token, unknown agent, malformed task).

## Pull requests

Describe what changed, why, and how you verified it. Note any change to the
agent protocol or message format explicitly so existing agents do not break
silently.
