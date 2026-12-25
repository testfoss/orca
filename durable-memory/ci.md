# Fork CI

Back to the [index](index.md).

[`testfoss.yml`](../.github/workflows/testfoss.yml) runs on every push to any branch or tag, and by hand. It builds the CLI, desktop app, web client, WSL guest, mobile web bundle and Linux native helpers, packages them, and smoke-tests the packaged CLI.

## Choices

- **Every push builds.** There is no path filter and no concurrency group, so a newer push never cancels an older build. GitHub still skips a push whose commit message contains `[skip ci]`; do not use it here.
- **One job, Linux x64.** It needs no secrets. macOS and Windows packages are not built; upstream's release jobs for them need its signing accounts.
- **Upstream's actions are reused** for dependencies, Rust helpers and Docker-built helpers, so upstream fixes arrive with a sync. The steps follow the `package` job in `pr.yml`.
- **It is a build, not a test run.** Unit and E2E tests are not part of it.

## Artifacts

Each run uploads `orca-linux-x64-<commit>` with an unsigned AppImage, deb and rpm, kept for 7 days.

```bash
gh run list --repo testfoss/orca --workflow testfoss.yml
gh run download <run-id> --repo testfoss/orca
```
