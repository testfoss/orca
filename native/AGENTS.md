# Orca native helpers

Part of [Orca](../AGENTS.md). Rust, Swift and C programs and Node addons used by the desktop app and server.

- `pnpm build:native` at the root builds the ones for this platform. On Linux it needs a running Docker daemon, because helpers are built against an old glibc.
- Build scripts are in [`config/scripts/native-build`](../config/scripts/native-build); the Rust version is pinned in [`rust-toolchain.toml`](rust-toolchain.toml).
- `orca-terminal-host` owns PTYs for the [terminal daemon](../src/main/daemon/AGENTS.md); `orca-sidecar` watches files.
- `windows-notifications`, `windows-power`, `windows-registry` and `windows-security` are packages in the root pnpm workspace.

Details: [terminal host](orca-terminal-host/README.md), [sidecar](orca-sidecar/README.md), [Wayland clipboard](wayland-clipboard/README.md).
