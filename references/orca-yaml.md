# orca.yaml and .worktreeinclude reference

This summarizes the Orca docs (`docs/site/content/docs/model/orca-yaml.mdx` in stablyai/orca). It is a fallback: the skill fetches the live docs on every run and they win when they differ.

Live source: https://raw.githubusercontent.com/stablyai/orca/main/docs/site/content/docs/model/orca-yaml.mdx

## orca.yaml keys (all optional)

| Key | Value |
|---|---|
| `scripts.setup` | Script string (a `|` block works). Runs in the new worktree after creation. |
| `scripts.archive` | Script string. Runs in the worktree before archive or removal. |
| `scripts.<other>` | Additional on-demand scripts. |
| `setupAgentStartupPolicy` | `start-immediately` (default) or `wait-for-setup`. A local **wait** setting in Orca still takes precedence. Always ask the user. |
| `issueCommand` | Template for linked issues; supports `{{artifact_url}}` and `{{issue}}`. |
| `defaultTabs` | List of `{title, command, color}`. The first tab's command is replaced when an agent launches. |
| `worktree.sharedDirectories` | Repo-relative directories that exist and are gitignored. They are linked, not copied. |
| `environmentRecipes` | Recipes for per-workspace cloud environments. |

- `setupRunPolicy` and `commandSourcePolicy` are Settings values, not `orca.yaml` keys.
- Invalid YAML or a duplicate key rejects the whole file.
- The file is limited to 256 KiB, and each string field to 64 KiB.
- On macOS/Linux, setup runs as Bash with `set -e`.

## Environment in setup

- `ORCA_ROOT_PATH`: the primary checkout.
- `ORCA_WORKTREE_PATH`: the new worktree.
- `ORCA_WORKSPACE_NAME`: the worktree directory name.

## Which checkout each setting comes from

| Setting | Read from |
|---|---|
| Setup, startup policy, defaultTabs | The new worktree's `orca.yaml` |
| sharedDirectories, `.worktreeinclude` | The primary checkout |
| Archive script | The primary checkout's `orca.yaml`, run inside the worktree |

## .worktreeinclude

- One literal path per line, relative to the repo root.
- Lines starting with `#` are comments; inline comments are not stripped.
- Globs and `!` negations are skipped.
- Only existing, gitignored entries are copied. Each worktree gets a private copy (an APFS clone on macOS).
- Limit: 2 GiB and 50,000 entries per worktree.
- Files are copied before setup runs.

## Behavior notes

- Settings → Repository decides whether setup runs automatically, asks, or is skipped.
- The command source can be orca.yaml only, local only, or both.
- Shared scripts need user approval.
- The CLI needs `--run-hooks` to run archive hooks, and `--setup run|skip|inherit` controls setup.
