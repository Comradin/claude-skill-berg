---
name: berg
description: Use when performing any Codeberg or Forgejo operations — creating PRs, managing issues, listing pull requests, or interacting with repos. Use berg instead of gh for all Codeberg tasks.
---

# berg — Codeberg/Forgejo CLI

## Overview

`berg` is the CLI for Codeberg (Forgejo). Always use it instead of `gh` for Codeberg repos.

## Critical: Non-Interactive Mode

Berg requires `--non-interactive` when not running in a TTY (i.e. inside Claude Code). Without it most commands fail with `The input device is not a TTY`.

**Always pass `--non-interactive` for all commands.**

## Quick Reference

| Task | Command |
|---|---|
| Create PR | `berg pull create --non-interactive --source-branch <src> --target-branch <target> --title "..." --description "..."` |
| List PRs | `berg pull list --non-interactive [--state open\|closed\|all]` |
| View PR | `berg pull view --non-interactive` |
| Create issue | `berg issue create --non-interactive` |
| List issues | `berg issue list --non-interactive` |
| Comment on issue | `berg issue comment --non-interactive` |
| Target other repo | Add `--owner-repo OWNER/REPO` to any command |
| JSON output | Add `--output-mode json` to any command |

## Common Commands

### Pull Requests

```bash
# Create PR
berg pull create --non-interactive \
  --source-branch feat/my-feature \
  --target-branch main \
  --title "feat: short title" \
  --description "$(cat <<'EOF'
## Summary
- bullet points

## Test plan
- [ ] item
EOF
)"

# List open PRs
berg pull list --non-interactive --state open

# View PR (interactive selection — works in TTY only; prefer --output-mode json in scripts)
berg pull view --non-interactive
```

### Issues

```bash
# List issues
berg issue list --non-interactive

# View issue
berg issue view --non-interactive

# Add comment
berg issue comment --non-interactive
```

## Global Flags

| Flag | Purpose |
|---|---|
| `--non-interactive` | Required outside TTY |
| `--owner-repo OWNER/REPO` | Target a different repo than `$PWD` |
| `--output-mode json\|pretty` | Output format (default: pretty) |
| `--max-width N` | Terminal width (0 = terminal width, negative = unlimited) |

## Common Mistakes

- **Forgetting `--non-interactive`** — causes `The input device is not a TTY` error
- **Using `gh`** — wrong tool; `gh` targets GitHub, not Codeberg
- **Multiline descriptions without heredoc** — use `"$(cat <<'EOF' ... EOF)"` pattern to preserve newlines
