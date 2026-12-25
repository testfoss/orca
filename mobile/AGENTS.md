# Orca Mobile

Part of [Orca](../AGENTS.md). React Native (Expo) app that pairs with an Orca runtime, directly or through the [relay](../cloud/AGENTS.md).

- Separate pnpm workspace with its own lockfile. Run commands from `mobile/` after `pnpm install --frozen-lockfile`.
- Before committing: `pnpm typecheck`, `pnpm run check:tests-typecheck`, `pnpm lint`, then `pnpm typecheck:node` from the root.
- It shares `../src/shared` and links `../src/packages/process-host`, so changes there can break the phone app.
- The desktop build embeds a web bundle from here (`pnpm build:mobile-web` at the root).
- A runtime method is unreachable from the phone until it has a [mobile route](../docs/ARCHITECTURE.md#adding-an-rpc-method).

Details: [README](README.md).
