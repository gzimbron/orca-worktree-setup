# Repository detection

## Ecosystems → setup command

| Evidence | Command |
|---|---|
| `package.json` (any lockfile, or none) | `pnpm install` |
| `pnpm-workspace.yaml`, `package.json` `workspaces`, `turbo.json`, `nx.json`, `lerna.json` | One `pnpm install` at the root (installs every workspace) |
| `package.json` `packageManager` pins yarn/bun/npm, or only `package-lock.json`/`yarn.lock`/`bun.lock` exists | Still `pnpm install`; mention it in the proposal so the user can override |
| `uv.lock` | `uv sync` |
| `poetry.lock` | `poetry install` |
| `requirements.txt` only | `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt` |
| `Gemfile` | `bundle install` |
| `composer.json` | `composer install` |
| `go.mod` | `go mod download` |
| `Cargo.toml` | `cargo fetch` |
| `pubspec.yaml` | `flutter pub get` (or `dart pub get` without Flutter) |
| `mix.exs` | `mix deps.get` |
| `.mise.toml` / `.tool-versions` | `mise install` first, if mise is the repo's tool manager |

Nested projects outside a JS workspace (e.g. `backend/go.mod`) get their own command with `(cd backend && ...)`.

## Post-install steps (add only when needed)

Skip any step that a `postinstall`/`prepare` script already runs.

| Evidence | Step |
|---|---|
| `prisma/schema.prisma` | `pnpm exec prisma generate` |
| `drizzle.config.*` with generated client | the repo's generate script via `pnpm run <script>` |
| `.husky/` without a `prepare` script | `pnpm exec husky` |
| A documented setup script (`setup`, `bootstrap` in package.json, README) | `pnpm run <script>` if it is non-destructive |

Never add steps that touch shared state: DB migrations against real databases, seeds, deploys, or anything requiring secrets the worktree lacks.

## Copy candidates for .worktreeinclude

Include when the file exists and is gitignored, at the root or inside any workspace package:

- `.env`, `.env.local`, `.env.development`, `.env.development.local`, `.env.test.local`
- `.dev.vars` (Wrangler), `.npmrc` when ignored, `local.properties`, `*.local.json` style literal files the app reads
- `config/master.key` (Rails), `.secrets.toml`-like local configs the README tells users to create

Exclude: `.env.example`/`.env.sample` (tracked anyway), dependency/build/cache dirs, editor settings, logs, OS files, large data dirs (suggest `worktree.sharedDirectories` for those instead).
