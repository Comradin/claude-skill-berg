# berg — Claude Code Skill

A [Claude Code](https://claude.ai/code) skill for using [`berg`](https://codeberg.org/RobWu/codeberg-cli), the Codeberg/Forgejo CLI.

## What it does

Teaches Claude to use `berg` correctly for all Codeberg operations — creating pull requests, managing issues, and avoiding the common pitfall of using `gh` (GitHub CLI) instead.

Key things the skill covers:

- Always passing `--non-interactive` when running outside a TTY (required in Claude Code)
- Pull request creation with proper multiline descriptions
- Issue management commands
- Global flags (`--owner-repo`, `--output-mode`, etc.)

## Installation

```bash
/plugin install berg@Comradin
```

Or add via URL:

```bash
/plugin install github:Comradin/claude-skill-berg
```

## Requirements

- [`berg`](https://codeberg.org/RobWu/codeberg-cli) installed and authenticated
- Claude Code

## License

MIT
