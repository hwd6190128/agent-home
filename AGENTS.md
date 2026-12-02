# Home Repo

Central launchpad for AI coding agents across sibling repositories (`../<repo>`).

## Workflow

1. **Locate or clone**: Resolve target repositories from the index below. Clone missing repos into `../<repo>` from their remote URL.
2. **Isolate multi-repo or parallel work**: Create feature branches via `git worktree add ../.worktrees/<feature>/<repo> -b <branch>` inside each target repo rather than editing main branches directly.
3. **Respect local repo truth**: Check the target repo's own `README.md`, `AGENTS.md`, and build configs (`package.json`, `go.mod`, `build.gradle`) for build and test commands.

## Team Repositories

- **FST-Auth** (`Go`): `../FST-Auth` — Authentication backend for FST (`git@github.com:payfazz/FST-Auth.git`)
- **FST-DWH-BF-V2** (`Go`): `../FST-DWH-BF-V2` — FST DWH BF V2 backend API (`git@github.com:payfazz/FST-DWH-BF-V2.git`)
- **FST-DWH-Frontend** (`React / CoreUI`): `../FST-DWH-Frontend` — FST DWH web dashboard (`git@github.com:payfazz/FST-DWH-Frontend.git`)
- **fazz** (`Monorepo`): `../fazz` — Fazz core monorepo (`git@github.com:payfazz/fazz.git`)
- **xfers** (`Python / Monorepo`): `../xfers` — Xfers monorepo (`https://github.com/Xfers/xfers.git`)
- **android-apps** (`Android / Monorepo`): `../android-apps` — Android apps monorepo (`git@bitbucket.org:hwd6190128/pma.git`)
- **nom-nom** (`Python / Flask / Docker`): `../nom-nom` — Flask web service (`git@github.com:payfazz/nom-nom.git`)

## Context Pointers

- **Architecture decisions**: Before changing Home Repo structure or agent delegation conventions, read `docs/adr/0001-home-repo-pattern.md` and `docs/adr/0002-hybrid-agent-delegation.md`.
- **Personal projects**: When working on personal, interview, or side projects outside the list above and `personal/repos.md` exists, read `personal/repos.md`.
