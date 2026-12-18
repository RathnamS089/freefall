# Fix This

A macOS menu bar panel that sends one prompt to Claude, Codex and Gemini at once, lets them work on a git repo in parallel, and shows what they changed. It is a native app: a Rust core (`src/`) linked into an Objective-C AppKit panel (`shell/main.m`), with no web view. Screen capture goes through Freefall's MCP server (`freefall mcp`), with macOS `screencapture` as the fallback.

This folder lives in a fork of [Freefall](https://github.com/walidboulanouar/freefall). Its own history is in [RathnamS089/harness](https://github.com/RathnamS089/harness).

## The panel

- **Composer** at the bottom: attachments chips, an auto-growing prompt (Return sends, Shift+Return adds a line), and one rail with:
  - a repo menu (path, branch, Change…),
  - an agents menu (Claude, Codex, Gemini, the Gemini model, scope: All Web / Academic / Code & Docs / Workspace, Deep search),
  - Attach, a Fix | Talk switch, show-my-screen and speak-replies toggles, the mic, and send.
- **Trace timeline** while Claude, Codex and Gemini are all running.
- **Scope** adds a line to each agent's instructions (Workspace keeps them to the repo and attachments, no web). **Deep** adds a review round in Fix mode, longer answers in Talk, and higher effort for each CLI.

## Build

Needs macOS 14+, the Command Line Tools, and rustup's cargo. The agents are the `claude`, `codex` and Gemini CLIs, signed in with their own OAuth logins.

```bash
cd fix-this
make app       # build/Fix This.app
make install   # copy to ~/Applications
make run       # install and open
```

## License

MIT, like Freefall. See [../LICENSE](../LICENSE).
