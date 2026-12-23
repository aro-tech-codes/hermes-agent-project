# Codex Build Prompt — PC Companion + Voice App (Kotlin Multiplatform)

Owner decision (23 Dec 2026): the PC companion and the voice app are built by the
owner himself in **one Kotlin Multiplatform project** with Codex. Copy everything
inside the block below and paste it into Codex as the first message in an empty
(or existing) project folder. Nothing outside the block needs to be pasted.

---

```text
You are building my personal AI agent's two client apps in ONE Kotlin
Multiplatform (KMP) project. Build a runnable MVP, verify it compiles, and keep
going phase by phase. Ask me only truly blocking questions; for everything else,
pick the sensible default, note it in the README, and continue.

## Context you must know

- I already run "Hermes Agent" (open-source agent by Nous Research) on a cloud
  Linux server (AWS EC2, Sydney). It is the brain: memory, model calls,
  scheduled work. Primary model is my ChatGPT subscription; free-model
  fallbacks are already configured and tested server-side. You do NOT build
  the brain and you do NOT touch model API keys.
- What is missing is (a) a small companion program on my Windows PC so the
  cloud agent can operate my PC with my permission, and (b) my own voice/text
  app (Android + desktop) to command the agent. That is your whole job.
- I am a Kotlin/KMP developer. Use Kotlin, Compose Multiplatform, coroutines,
  Ktor client, kotlinx.serialization. Clean, readable code I can maintain.
- Hard constraints: $0 / free libraries only, no paid services, no hardcoded
  secrets anywhere, small footprint (my PC disk is low — the companion must be
  megabytes, not gigabytes; no Electron, no bundled JVM bloat beyond what
  Compose Desktop needs; prefer a native-feeling lightweight build and tell me
  the final size). Single user: only me. Windows is the desktop target.

## Security architecture (non-negotiable)

- The companion connects OUTBOUND from my PC to the server. It must never open
  a listening port on my PC and never require router/port-forwarding changes.
- No public unauthenticated endpoint anywhere. Transport is either:
  (1) Tailscale/private network between PC, phone, and server, or
  (2) WSS/HTTPS with a long random pairing token.
  Design for (2) with a server URL + token in settings so (1) also just works
  by pointing the URL at the private address. Document both options in README.
- Pairing: first run shows/generates a pairing flow — I enter server URL +
  token once; token is stored in OS secure storage (Windows Credential Manager
  / Android Keystore via a small expect/actual wrapper), never in plain files,
  never logged, never committed. Provide a "disconnect / forget token" action.
- The companion only touches folders I explicitly allow in its settings
  (allowed roots). Default: one test folder only. Every file path from the
  server is canonicalized and rejected if it escapes an allowed root
  (path-traversal proof, including symlinks/junctions where feasible).
- Approval gate: read/list/build/test may run directly. Delete, move/overwrite
  outside a scratch area, install software, send messages, kill processes, or
  anything destructive/irreversible must first send an approval request to my
  app and wait for Allow/Deny (with timeout = deny). The request shows exactly
  what will happen (command/path) in plain words.
- Audit log: every tool call (time, tool, arguments summary, approved?,
  result summary) appended to a local log file I can open from the companion
  UI. Secrets/tokens never appear in the log.
- Kill switch: one click in companion + app pauses all PC control instantly.

## Part A — PC Companion (Windows desktop, Compose Desktop)

A small tray-friendly desktop app:
- Status window: connected/disconnected to server, server URL, allowed roots
  (add/remove folder), approval mode, pause/resume, open audit log, forget
  token. Minimizes to system tray; visible activity indicator whenever a tool
  runs (this matters — I demo "watch my PC work from my phone", so activity
  must be visible on screen: current action text + spinner, plus optional
  toast notifications).
- Auto-reconnect with backoff; heartbeat so the server/app know the PC is
  online/offline; clean shutdown.
- Tools the server can call (each with timeout + output size cap, results
  returned as structured JSON):
  1. `pc.status` — online, OS, companion version, allowed roots, paused?
  2. `fs.list` — list a directory inside an allowed root.
  3. `fs.read` — read a text file (size cap, binary rejected with clear error).
  4. `fs.write` — write/create a text file inside an allowed root
     (overwrite of existing file = approval-gated unless in scratch folder).
  5. `fs.delete` — always approval-gated.
  6. `shell.run` — run a command in a working directory inside an allowed
     root; stream stdout/stderr back in chunks; timeout; kill on timeout;
     destructive-looking commands (del/rm/format/shutdown/installers etc.)
     are approval-gated by a denylist classifier, and I can switch shell to
     "always ask" mode.
  7. `build.run` — convenience wrapper: run a configured build/test command
     for a project folder and return pass/fail + tail of output.
  8. `screen.screenshot` — optional, approval-gated, returns a downscaled PNG
     so I/agent can see the PC state during a demo. Mark clearly in UI when
     taken. (Phase 3 if it complicates the MVP.)
- All tool inputs validated; unknown tool = structured error, never a crash.

## Part B — Voice/Text App (Android + Desktop, same KMP project, shared UI)

- Chat screen: message list, streaming agent replies (token/chunk streaming
  over the same connection), send text, connection state, current model name
  shown (server reports it, e.g. primary vs fallback), PC online/offline chip.
- Voice: big mic button; speech-to-text using the platform recognizer
  (Android SpeechRecognizer; desktop: platform option or push-to-talk stub
  with clear TODO if no free option — do not add a paid STT service).
  Recognized text is ALWAYS shown in the input box for me to edit before
  sending — never auto-send voice. Replies optionally spoken via TTS with a
  mute toggle (default off).
- Approvals: incoming approval requests appear as cards (what, where, plain
  words) with Allow / Deny buttons; also a pending-approvals list; expired
  requests shown as denied.
- Settings: server URL, token (secure storage as above), TTS toggle, theme.
  Single-user: the token IS the login; no accounts system.
- Activity feed: recent PC actions (from audit events) so I can see what the
  agent did on my PC.

## Backend contract — you define it, mock it, document it

The server side (Hermes on my cloud box) will be wired to your contract after
the MVP, so define a clean, versioned contract and build against a mock:
- One authenticated WebSocket (WSS) connection per client (app, companion),
  JSON messages with `type`, `id`, `ts`, `payload`. Define message types for:
  auth/hello, heartbeat, chat.send, chat.chunk, chat.done, chat.error,
  approval.request, approval.decision, tool.call, tool.result, tool.progress,
  pc.status, model.status, audit.event, error.
- Also define the minimal REST equivalents only if truly needed; prefer the
  single socket. Write the full contract in `docs/CONTRACT.md` with example
  JSON for every message, error codes, timeouts, and reconnection rules.
- Ship a tiny local mock server (Kotlin/JVM, in a `mock-server` module) that
  implements the contract: echoes chat with fake streaming, relays tool calls
  to a connected companion, relays approval requests to the app, reports fake
  model/PC status. This lets me demo phone -> mock -> PC end-to-end today,
  before the real server is wired. The mock must require the same token auth.
- Keep the contract transport-agnostic enough that the real Hermes side can
  implement it later without changing the apps.

## Project structure & quality bar

- Modules: `shared` (models, contract, client logic), `companion` (desktop),
  `app` (Android + desktop UI), `mock-server`. Gradle version catalog,
  Compose Multiplatform, Material 3, dark theme default.
- Tests: unit tests for path-safety (traversal rejected), approval classifier,
  contract serialization round-trips, reconnect/backoff logic. They must pass.
- README: how to build/run each part, how to pair, how to run the mock demo,
  security model in plain words, final companion size, known limitations.
- `.gitignore` covering tokens, logs, build outputs, local config. A
  `config.example` with placeholder URL/token only.
- No analytics, no tracking, no third-party calls besides my server.

## Phases — build in this order, verify each before moving on

1. MVP: contract + mock server + companion (status, fs.list/read/write,
   shell.run with caps, audit log, tray/status UI) + app (chat streaming,
   approvals, PC/model status, settings). End-to-end demo through the mock:
   I type in the app, companion lists/reads a file in the test folder,
   result comes back; a delete request waits for my Allow.
2. Voice in/out, activity feed, approval polish, notifications.
3. Screenshot tool, build.run presets, packaging (Windows installer/MSIX or
   portable zip; Android APK), auto-start companion with Windows (opt-in).

After each phase: run the builds (`:companion`, `:app` Android + desktop,
`:mock-server`) and tests, fix failures, and give me a short report: what
works, how I run it, what is stubbed, companion size. Do not claim a phase
works unless you actually built and ran/tested it. If something in this
prompt conflicts with a platform limit, tell me plainly and propose the
closest free alternative instead of silently dropping it.

Start with Phase 1 now.
```

---

## Notes for the owner (not part of the prompt)

- Paste the block into Codex inside a fresh folder/repo for the KMP project.
- The mock server means the demo works before the cloud Hermes side is wired;
  wiring Hermes to `docs/CONTRACT.md` is the following step, done together.
- Keep the token out of git and chat; enter it only in the apps' settings.
- Telegram backup remains planned separately; it is intentionally not in this
  prompt so the KMP project stays focused.
