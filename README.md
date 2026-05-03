# ai-tournament

> Run three AIs against each other in one tmux window. Broadcast your prompt to all three at once, then pick the best answer.

This is the working setup behind the article [**Don't Pick One AI. Run Three Against Each Other.**](https://harrisonsec.com/blog/dont-pick-one-ai-run-three/).

It's three small files:

| file | what it does |
|---|---|
| `prj`  | one command → tmux session with `codex`, `claude`, `gemini` running side-by-side, plus a shell pane |
| `tmx`  | fzf session picker — quickly attach to or switch between tournament sessions |
| `tmux.conf` | the prefix, broadcast toggle, and status bar that make the workflow ergonomic |

---

## Why

Most people who use multiple AIs assign each one a role: *"Claude for writing, GPT for code, Gemini for research."* That's a planned economy — and your assignments are constantly wrong as the models update.

The tournament approach is a market: same prompt to all three, let the best output win. You don't need to solve "which AI is best." You let them prove it on the actual task.

The catch is friction. Opening three terminals and pasting the same prompt three times kills the loop. So this repo exists to make running three AIs as easy as running one.

---

## Demo

```text
$ prj ai-tournament       # opens tmux with codex, claude, gemini, shell
$ <prefix> b              # turns on broadcast — keystrokes mirror to all 3
$ <type your question>    # all 3 receive it
$ <prefix> b              # turn broadcast off, read each answer, pick the winner
```

A real run from the article — *"Should I drive or walk to the car wash 30m from my house?"* — produced:

- **codex**: "Walk." ❌
- **claude**: "Walk." ❌
- **gemini**: "You should drive. Your car needs to be physically present at the facility to be cleaned." ✅

Two out of three confidently gave a wrong answer. If you'd asked only the popular one, you'd walk to the car wash without the car. The tournament surfaces the divergence; you judge.

---

## Install

```bash
git clone https://github.com/harrison001/ai-tournament.git
cd ai-tournament

# 1. tmux config (or merge into your existing ~/.tmux.conf)
cp tmux.conf ~/.tmux.conf

# 2. put the scripts on PATH
install -m 0755 prj tmx ~/.local/bin/

# 3. reload tmux
tmux source-file ~/.tmux.conf 2>/dev/null || true
```

You also need the three AI CLIs on your PATH:

| AI | install |
|---|---|
| Codex | https://github.com/openai/codex |
| Claude Code | https://docs.claude.com/en/docs/claude-code |
| Gemini CLI | https://github.com/google-gemini/gemini-cli |

Sign in to each one separately (`codex login`, `claude` once, `gemini`).

---

## Usage

### `prj` — launch a tournament session

```bash
prj                      # use current directory; session name = basename(pwd)
prj /path/to/project     # use that directory
prj myproject            # look up $PRJ_BASE_DIR/myproject (default: ~/projects)
```

What it does:

1. Creates (or attaches to) a tmux session named after the project.
2. Splits the window into 4 tiled panes.
3. Launches `codex`, `claude`, `gemini` in panes 0–2, leaves pane 3 as a shell.
4. Pins the window title so frontends like Codex don't rename it.
5. If `project_context.md` exists in the project dir, `cat`s it into all three AI panes — instant shared context.

### `tmx` — fast session picker

```bash
tmx                      # 0 sessions → start a new tmux
                         # 1 session  → attach
                         # 2+         → fzf picker
```

### Broadcast (`<prefix> b`)

The included `tmux.conf` binds **`<prefix> b`** to `synchronize-panes`. When ON, every keystroke goes to all panes at once and the status bar turns red as a visual reminder. Type the prompt once, hit enter, watch three AIs argue.

Toggle off before reading answers — otherwise you'll send your `q` to all three and quit them simultaneously (ask me how I know).

### Prefix key

The config remaps the tmux prefix to **`Ctrl+a`** (instead of the default `Ctrl+b`). If you want to keep the default, edit `tmux.conf`.

---

## Project context

If a file named `project_context.md` exists in the directory you launch `prj` from, all three AIs receive its content via `cat project_context.md` on startup. This is useful when you want the same brief loaded into every AI for the session — e.g. a problem statement, a decision question, or a code review brief.

Example:

```markdown
# project_context.md
We are choosing between A) gRPC, B) NATS, C) plain HTTP for service-to-service.
Constraints: < 5ms p99, multi-region, 200 services. Cost matters.
Argue for one option and rebut the other two.
```

`prj` → broadcast → paste → three competing arguments.

---

## License

MIT — use it, modify it, ship it.
