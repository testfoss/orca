# Agents, providers and connectivity

Back to the [index](index.md). Answers to eight questions, read from the source and product docs at upstream `b7888bb9a3` on 2026-12-25. Nothing here was tested by running agents or pairing machines. "Not found" means a search of the source found no such code.

## 1. How do agents talk to each other?

Through Orca, not directly. There is no A2A or similar standard protocol between agents. Orca has its own **mailbox**: an agent runs the `orca orchestration` CLI, the CLI calls the runtime over RPC, and the runtime stores the message in SQLite.

- **Commands:** `send`, `check`, `ask`, `reply`, `worker-start`. Agents learn them from a [bundled skill](../src/cli/skills/guides/orchestration.md).
- **Message:** sender, recipient, subject, body, type, priority, thread and JSON payload. Types are `status`, `dispatch`, `worker_done`, `merge_ready`, `escalation`, `handoff`, `decision_gate`, `question` and `heartbeat` ([schema](../src/main/runtime/orchestration/db/schema/create-core-tables-sql.ts)).
- **Work model:** a Run holds Tasks (with dependencies). Each attempt at a Task is a Dispatch, and a worker finishes it with `worker_done`.
- **Delivery to a chat agent:** the whole message arrives as a chat message.
- **Delivery to a terminal agent:** Orca types a short notice into its PTY telling it to run `orca orchestration check`. The message text itself is not typed.
- **Between computers:** paired Orcas relay the mail over their own RPC connection (`send --on <server>`, `worker-start --on <server>`).

Orca to an agent is a separate link; see question 7.

## 2. Is a PTY used?

Yes, for every terminal and every agent run in terminal mode.

- A separate daemon owns terminal sessions, so agents survive closing the app.
- The PTYs are held by [`orca-terminal-host`](../native/orca-terminal-host/README.md), a Rust program: `portable-pty` on macOS and Linux, ConPTY on Windows. `node-pty` is the fallback.
- Chat mode does not drive the agent's terminal UI. It exchanges structured messages with the agent process.

## 3. A provider's budget runs out. How does context move to another provider?

**By hand.** Automatic failover from one provider to another was not found.

| What happens                                                                                           | Automatic?               | Context                                |
| ------------------------------------------------------------------------------------------------------ | ------------------------ | -------------------------------------- |
| Wait for the limit to reset, then continue (Claude and Codex chats)                                    | Yes, on by default       | Same conversation                      |
| Switch to another saved account of the **same** provider (Claude, Codex, Antigravity, OpenCode, Devin) | Optional, off by default | Same conversation                      |
| Switch the agent inside a chat, for example Claude to Codex                                            | No                       | An excerpt goes with your next message |
| **Hand off to agent**, also offered on the usage-limit card                                            | No                       | A new session starts with a prompt     |

What crosses to the other provider is text, not the provider's session:

- **In-chat switch:** goal and state plus selected messages and tool results, limited to 36,000 characters. Long parts are shortened and marked ([code](../src/shared/native-chat/transcript/agent-session-handoff-context.ts)).
- **Hand off:** either a focused prompt, or a full one that points the new agent at the saved transcript file when there is one.
- Hidden reasoning and the provider's cache do not carry over. Files in the worktree are still there.

An orchestration coordinator can also start a replacement with `worker-start --retry-of <dispatch> --agent <other>`. That reuses the workspace. The coordinator decides; Orca does not.

## 4. Are rate limits monitored?

Yes, for 14 providers: Claude, Codex, Gemini, OpenCode Go, Kimi, MiniMax, Grok, Antigravity, Cursor, Copilot, ZCode, Muse, DeepSeek and Mistral Vibe.

- **Source:** mostly each provider's usage API, called with the login the CLI already has. Examples are `api.anthropic.com/api/oauth/usage` and `chatgpt.com/backend-api/wham/usage`. Others use a CLI (`agy -p /usage`), a key or cookie you add, or local logs (Muse).
- **Live source:** Claude Code's status-line data, which also works with polling off.
- **Timing:** every 15 minutes by default, while someone is viewing usage. Normally at least 5 minutes apart, with backoff after failures and respect for `Retry-After`.
- **Shown:** percent used, reset time and credit balance. The warning colour starts at 80%.
- **Hitting a limit** is detected separately, from the agent's own error. That is what triggers the actions in question 3.

These readings are informational. Choosing another provider because one is nearly used up was not found. Many of these endpoints are not public APIs, so they can change. Code: [`src/main/rate-limits`](../src/main/rate-limits).

## 5. Which workflows are supported, and how is a provider chosen?

| Workflow                                                                  | Started by                                          |
| ------------------------------------------------------------------------- | --------------------------------------------------- |
| One agent per worktree, or several agents on the same task to compare     | You                                                 |
| Coordinator with workers, task dependencies, questions and decision gates | An agent or you, through the CLI                    |
| Scheduled automations                                                     | Cron or preset schedule                             |
| Bots started by events                                                    | Slack, GitHub, Linear, Gmail, Calendar or a webhook |
| Hand-off to another agent                                                 | You                                                 |

There is no visual workflow builder in what was reviewed. Task dependencies are created with CLI commands. The docs mark orchestration as experimental.

Choosing a provider:

1. The first-run **wizard** asks for chat or terminal, then a default agent.
2. **Settings → Agents** changes the default: Auto, Blank Terminal or one agent. Auto takes the first installed agent in a [fixed order](../src/shared/agent-launch/catalog/tui-agent-selection.ts), starting with Claude.
3. The workspace launcher lets you choose each time.
4. Workers use `--agent` (and `--model` for some agents). Automations use `--provider`.

Routing by cost, quota or task type was not found.

## 6. How many providers are supported?

**47 built-in agent IDs** ([list](../src/shared/agent-launch/catalog/tui-agent.ts)). The count includes variants, such as Claude and Claude Agent Teams, OpenCode 1 and 2, and Qoder and Qoder CN. Any other CLI can be run in a terminal without the integration.

Depth varies: 26 of them have structured chat, 14 providers have usage tracking, and 5 have automatic account switching. Claude Code, Codex and Antigravity (`agy`) have all three. See [supported agents](../docs/site/content/docs/agents/supported.mdx).

## 7. Its own harness, or third-party ones?

It **orchestrates third-party harnesses**. The model loop, tools and login belong to each CLI. Orca adds worktrees, terminals, chat UI, mail, scheduling, accounts and remote access.

| Agent                    | How Orca connects in chat mode             |
| ------------------------ | ------------------------------------------ |
| Claude                   | Claude Agent SDK                           |
| Codex                    | Codex `app-server`                         |
| Pi                       | Pi's RPC mode                              |
| The other chat agents    | Agent Client Protocol (ACP)                |
| Terminal mode, any agent | PTY, plus hooks for status where supported |

Orca bots are also run by one of these agents, with added memory, tools and triggers.

## 8. Web interface, and computers that only have outbound access?

**Web interface: yes.** A running Orca serves a browser client on its own port (default 6768), using the same React UI. `orca serve` runs it without a desktop. `orca pair` prints the link.

**WebSocket: yes.** Browser, desktop, phone and CLI clients reach a remote runtime over WebSocket, with end-to-end encryption on top (NaCl). The local CLI uses a Unix socket or named pipe.

**Outbound-only computers:**

| Connection                                                | Works with only outbound access?                                                                                                                         |
| --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Phone to computer                                         | Yes, through Orca Relay. Both sides connect out on port 443. The computer must be signed in to Orca.                                                     |
| Desktop or browser to your own other computer             | **No.** It needs a direct route: LAN, Tailscale, WireGuard, SSH forwarding or a tunnel.                                                                  |
| Computer to an agent that another account shared with you | Yes, through Orca Relay, but limited to that shared agent. Agent mail needs a recent Orca on the host. Read from code, not covered in the docs reviewed. |

Relay pairing between your own computers exists in the code but is [behind a test switch](../src/shared/remote-runtime/pairing/runtime-relay-endpoint.ts), `ORCA_TEST_RUNTIME_RELAY_PAIRING`. It works only in unpackaged development builds, never in a release.

**What to use today:** Tailscale on each computer. It needs only outbound access in most networks, and Orca's docs recommend it. Then pair the computers, and `--on <server>` starts workers and sends mail across them.

The relay server is in [`cloud/`](../cloud/README.md) under MIT, and `ORCA_RELAY_URL` changes the relay address. Running your own also needs a compatible sign-in service, and the production deployment files are private.

## Gaps this leaves

- Automatic failover to another provider, with context.
- Choosing a provider by remaining quota.
- Relay connections between your own computers in a release build.
