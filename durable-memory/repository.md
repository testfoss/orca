# Repository findings

Back to the [index](index.md). Checked against upstream `b7888bb9a3`. [ARCHITECTURE.md](../docs/ARCHITECTURE.md) is the authority; this page is the short version.

## How it fits together

One idea explains most of the code: a **runtime** owns the projects, workspaces, terminals and agents on one machine and answers one RPC protocol. The Electron app hosts a runtime, and so does the headless server, `orcad`. Windows, the CLI, phones and other computers are clients.

| Path                          | What it is                                                          |
| ----------------------------- | ------------------------------------------------------------------- |
| `src/main`                    | Electron main process, the runtime, `orcad` and the terminal daemon |
| `src/renderer`, `src/preload` | React UI and its bridge; also the web client                        |
| `src/cli`                     | The `orca` command                                                  |
| `src/shared`                  | Types and logic used by several processes, imported as `#shared/…`  |
| `src/packages/process-host`   | The library every subprocess should start through                   |
| `native`                      | Rust, Swift and other native helpers                                |
| `mobile`                      | Expo app                                                            |
| `cloud`                       | Relay and push gateway                                              |
| `docs/site`                   | Documentation site                                                  |
| `config`                      | Build, packaging, lint and check scripts                            |

## Easy to get wrong

- There are four separate pnpm installs: the root, `mobile/`, `cloud/` and `docs/site/`. Each has its own lockfile.
- Runtime code also runs in `orcad`, so `src/main/runtime` must not import `electron`.
- Build the CLI before electron-vite. The CLI build writes files in `out/main` that electron-vite replaces.
- A Linux package build needs Docker, because native helpers are compiled in an Ubuntu 20.04 image for older glibc.
- Files under `docs/` are ignored by Git unless `.gitignore` allows them. Put fork notes in `durable-memory/`.
- `check:changed` runs the checks that a change needs. `lint-staged` runs on commit once dependencies are installed.
