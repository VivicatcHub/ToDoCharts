# Contributing to ToDoCharts

Thanks for your interest! 🎉

## Workflow

> [!IMPORTANT]
> Please **open a pull request** — don't push directly to `main`.

1. Fork the repo and create a branch: `git checkout -b feat/my-feature`
2. Make your changes and check that the project still type-checks, lints and builds (there is no test suite yet):
   ```sh
   npm ci
   npx next typegen
   npx tsc --noEmit
   npm run lint
   npm run build
   ```
3. Commit following the convention below.
4. Open a pull request describing **what** you changed and **why**.

## Commit convention

This project uses [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<optional scope>): <short description>
```

| Type       | Use for                                   |
| ---------- | ----------------------------------------- |
| `feat`     | a new feature                             |
| `fix`      | a bug fix                                 |
| `docs`     | documentation only                        |
| `style`    | formatting, no code change                |
| `refactor` | code change that is neither fix nor feat  |
| `perf`     | performance improvement                   |
| `test`     | adding or fixing tests                    |
| `chore`    | tooling, dependencies, config             |

Examples:

```
feat: auto reconnect google drive
fix: google drive displayed at left in split mode
docs(readme): update screenshots
```

## Reporting a bug

Open an issue with steps to reproduce, what you expected and what happened.
