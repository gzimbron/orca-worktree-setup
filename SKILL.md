---
name: orca-worktree-setup
description: "Trigger: orca.yaml, .worktreeinclude, Orca setup/archive script, copy .env to worktree. Analyze a repo or monorepo and propose Orca worktree setup for approval."
license: Apache-2.0
metadata:
  author: "gzimbron"
  version: "2.2"
---

## Activation Contract

Load when the user wants Orca to prepare new worktrees: copy gitignored files (`.env`, local configs) and run install/setup commands, or edit `orca.yaml` / `.worktreeinclude`.

## Hard Rules

- Write everything user-facing (proposal, evidence lines, skipped reasons, question, final report) in the team's language: the language of the user's messages; if unclear, the language of the repo's `AGENTS.md`/`README`. Never default to English. Comments inside `orca.yaml` / `.worktreeinclude` follow the repo docs' language. Keys, paths, and commands stay verbatim.
- Analyze the repo yourself; never ask the user which files or commands to use. The user only approves or corrects one proposal. The single exception is `setupAgentStartupPolicy`: always ask it inside that same proposal, never decide it silently.
- JS/TS: always use `pnpm` (`pnpm install`, `pnpm exec`, `pnpm --filter`). NEVER use `npm` or `npx`, even if `package-lock.json` exists. Use another manager only when the user explicitly says so.
- Never read, print, or copy the contents of `.env*` or other secret files. Check only that they exist and are gitignored.
- List a `.worktreeinclude` entry only if it exists and `git check-ignore -q -- <path>` succeeds. One literal path per line; no globs or `!`.
- Never list dependency or build dirs (`node_modules`, `.venv`, `vendor`, `target`, `dist`, `build`, `.svelte-kit`, `.next`, caches); setup rebuilds them.
- No file copies (`cp`) or secrets inside `orca.yaml`; copying belongs in `.worktreeinclude`.
- Fetch the official docs on every run (Step 0); they win over `references/orca-yaml.md` when they differ. Use only keys accepted by the docs. Merge into existing files; keep unrelated keys. Do not commit unless asked.

## Execution Steps

0. Fetch the official reference: `curl -fsSL https://raw.githubusercontent.com/stablyai/orca/main/docs/site/content/docs/model/orca-yaml.mdx`. Compare its keys, defaults, and `.worktreeinclude` rules with `references/orca-yaml.md`; use the docs for anything new or changed and list those differences in the proposal. If the fetch fails, say so and continue with the local reference.
1. `cd "$(git rev-parse --show-toplevel)"`. Read existing `orca.yaml`, `.worktreeinclude`, `.gitignore`.
2. Detect ecosystems and monorepo layout with `references/detection.md`.
3. Find copy candidates: `git ls-files --others --ignored --exclude-standard --directory`, filtered to env and local config files at the root and in every workspace package (e.g. `apps/web/.env`). Exclude the dirs from Hard Rules.
4. Build the setup script: one install per ecosystem, then only the post-install steps the repo needs and does not already run (codegen, sync). Use `set -e`-safe commands.
5. Present ONE proposal: the full `.worktreeinclude` and `orca.yaml`, with one line of evidence per entry (the file that justified it), plus anything skipped and why. In the same message, ask whether the agent should wait for setup before starting (`setupAgentStartupPolicy: wait-for-setup`) or start immediately (`start-immediately`, Orca's default); recommend `wait-for-setup` when the agent needs setup results (dependencies, codegen, database) to run tests or the app. Keep an existing value as the suggested default. Then ask one yes/correct question.
6. After approval, write both files and validate: `ruby -ryaml -e 'p YAML.safe_load(File.read("orca.yaml"))'`.

## Output Contract

Return, in the team's language, whether the official docs were fetched (and any differences found), the chosen `setupAgentStartupPolicy`, the paths written, the final contents, the validation result, skipped entries with reasons, and the reminder: commit both files on the base branch (Orca reads `.worktreeinclude` and the archive script from the primary checkout), and Orca asks to approve the script on first run.

## References

- `references/detection.md`: ecosystem, monorepo, and copy-candidate detection.
- `references/orca-yaml.md`: accepted keys, env vars, `.worktreeinclude` format, checkout sources.
