# orca-worktree-setup

Agent skill that analyzes a repo or monorepo and proposes an [Orca](https://github.com/stablyai/orca) worktree setup for approval: a `.worktreeinclude` for gitignored files to copy (`.env`, local configs) and an `orca.yaml` setup script (dependency install, codegen).

## Install

With [skills.sh](https://skills.sh):

```bash
npx skills add gzimbron/orca-worktree-setup
```

Global install (all projects), non-interactive:

```bash
npx skills add gzimbron/orca-worktree-setup -g -y
```

## Usage

Ask your agent something like "set up orca.yaml for this repo" or "copy .env to new Orca worktrees". The skill inspects the repo, then shows one proposal to approve or correct before writing files.

## Contents

- `SKILL.md`: activation contract, rules, and steps.
- `references/detection.md`: ecosystem, monorepo, and copy-candidate detection.
- `references/orca-yaml.md`: accepted `orca.yaml` keys and `.worktreeinclude` format.

## License

Apache-2.0
