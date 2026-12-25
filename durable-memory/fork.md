# Fork decisions

Back to the [index](index.md).

## Origin

- `testfoss/orca` is a public GitHub fork of `stablyai/orca`, created 2026-12-25.
- Fork work starts from upstream `b7888bb9a3a69a0c8971f1081e965a692adb7d27`. Only `main` was copied; upstream branches and tags were not.

## Licence

Orca is MIT, copyright Lovecast Inc. Like the other testfoss forks, this one keeps the upstream licence unchanged and adds no second licence. Fork additions are under the same MIT licence. MIT requires the copyright and permission notice to stay in every copy, so do not edit or remove `LICENSE`.

## Branches

Work happens on `main`, as in `testfoss/n8n`. Most testfoss forks use a `testfoss-demo` branch beside a clean upstream branch. That was rejected here because GitHub runs a push workflow only from the pushed commit: a clean mirror branch would lack `testfoss.yml` and would not build.

## What the fork adds

- `.github/workflows/testfoss.yml`: see [Fork CI](ci.md).
- `durable-memory/`, and `AGENTS.md` in `mobile/`, `cloud/`, `native/` and `docs/site/`.
- An opening section in the root `AGENTS.md`, a parent link in the older nested ones, and a closing section in `README.md`.

No product code is changed.

## Syncing upstream

`origin` is `testfoss/orca` and `upstream` is `stablyai/orca`.

```bash
git fetch upstream main
git merge upstream/main
git push origin main
```

Conflicts should only appear in the `AGENTS.md` files and `README.md`; keep both sides.
