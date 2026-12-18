# Halo

Halo connects the closed coding agents you already use, Claude, Codex and Gemini, each great in its own way, so they can work side by side and you can see and steer all of them from one macOS menu bar panel. It is a native app: a Rust core (`src/`) linked into an Objective-C AppKit panel (`shell/main.m`), with no web view. It uses Freefall's MCP server (`freefall mcp`) to see the screen and, only when you click Send, to type into another app.

This folder lives in a fork of [Freefall](https://github.com/walidboulanouar/freefall). Its own history is in [RathnamS089/halo](https://github.com/RathnamS089/harness).

## Modes

- **Fix**: one prompt goes to Claude, Codex and Gemini at once, each in its own git worktree on your repo, with reviews between them.
- **Talk**: ask the agents a question and get spoken or written answers.
- **Watch**: follow the agents you are already running elsewhere (Claude Code, Codex and Gemini/Antigravity in a terminal, the Claude desktop app).
  - Reads their local session logs, read-only, and the screen through Freefall, only while one of those apps is in front.
  - Shows one lane per agent on a shared timeline, with `=` where agents did the same thing and `≠` where they differ, plus stats: current state, tokens and cost, tests, errors, files touched.
  - Flags an agent that is stuck, breaks one of your goals, or shows an error, and offers a suggestion card. Nothing is typed into another app unless you click Send.

## The composer

Attachments chips, an auto-growing prompt (Return sends, Shift+Return adds a line), and one rail with a repo menu, an agents menu (Claude, Codex, Gemini, Gemini model, scope, Deep search), Attach, Fix | Talk | Watch, show-my-screen and speak-replies toggles, the mic and send. In Watch mode, what you type becomes a goal for the agents you pick.

## Build

Needs macOS 14+, the Command Line Tools, and rustup's cargo. The agents are the `claude`, `codex` and Gemini CLIs, signed in with their own logins.

```bash
cd halo
make app       # build/Halo.app
make install   # copy to ~/Applications
make run       # install and open
make snapshot  # render the panel offscreen with made-up data
```

Settings live in `~/.halo` (copied from `~/.fix-this` on first start).

## License

MIT, like Freefall. See [../LICENSE](../LICENSE).
