# Halo

Halo connects the closed coding agents you already use, Claude, Codex and Gemini, each great in its own way, so they can work side by side and you can see and steer all of them from one macOS menu bar panel. It is a native app: a Rust core (`src/`) linked into an Objective-C AppKit panel (`shell/main.m`), with no web view. It uses Freefall's MCP server (`freefall mcp`) to see the screen and, only when you click Send, to type into another app.

This folder lives in a fork of [Freefall](https://github.com/walidboulanouar/freefall). Its own history is in [its own repo](https://github.com/RathnamS089/harness).

## Three agents, one task, in your IDE

This is what Halo is for. Halo watches only your IDE (Antigravity, VS Code, Cursor, Zed, Xcode and others), through Freefall, and its panel only ships your prompt.

1. **You give one task** in Halo's panel, for example "fix the security issues in this repo".
2. **Codex, Claude and Gemini each do it on their own**, each in its own git worktree, so they never step on each other.
3. **Each agent writes its own points into the IDE.** As an agent finishes, its write-up (what it changed, what it says, how another agent reviewed it) goes to `.halo/<agent>.md` in your repo. Git never sees that folder, and the agent's pointer moves onto the file.
4. **Where two agents agree, the change lands.** Halo compares the agents' diffs hunk by hunk. A change that two or more agents made the same way (same file, same place, mostly the same new lines) is applied to your working tree, but only if it applies cleanly. Your editor jumps to it, and the pointer turns into an "agreed" pointer in both agents' colors. Nothing is committed: you review the change in your diff and keep it or revert it.

### Agent cursors

Every agent has its own pointer, drawn over your editor where it is working, with a tag like "Claude · editing auth.py:42": Codex is white, Claude orange, Gemini Google's four colors. When Codex runs a model from another family, its white mixes with that model's color. When two agents touch the same file, each pointer gets an outline in the other agent's color, and click rays show while a step is running. When an agent's edit lands and your editor is in front, the editor opens that file at the changed line through its own open-file link, never with keystrokes. It waits until you have left the mouse and keyboard alone for 3 seconds. Both features are on by default, with switches in the Agents menu. To put the pointer exactly on the line, give Halo Accessibility permission.

## Modes

- **Fix**: one prompt goes to Claude, Codex and Gemini at once, each in its own git worktree on your repo, with reviews between them. When they finish, what two agents agree on is applied to your files (see above).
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
