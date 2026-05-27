# claude-sessions

A lightweight terminal UI for browsing, resuming, and deleting [Claude Code](https://claude.ai/code) sessions.

![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue) ![No dependencies](https://img.shields.io/badge/dependencies-none-green)

## Features

- Lists all Claude Code sessions found under `~/.claude/projects/`, sorted by most recently used
- Shows the first prompt of each session as its title
- Displays the session's original working directory and age
- Resume a session in its original working directory with one keypress
- Delete sessions with a confirmation prompt
- No external dependencies — uses Python's built-in `curses`

## Requirements

- Python 3.9+
- `claude` CLI installed and available in `PATH`

## Installation

1. Copy the script to a directory on your `PATH`:

```bash
cp claude-sessions ~/.local/bin/claude-sessions
chmod +x ~/.local/bin/claude-sessions
```

2. Make sure `~/.local/bin` is in your `PATH`. Add the following to your `~/.zshrc` or `~/.bash_profile` if it isn't already:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

3. Open a new terminal and run:

```bash
claude-sessions
```

## Usage

```
claude-sessions
```

### Keybindings

| Key | Action |
|-----|--------|
| `↑` / `k` | Move up |
| `↓` / `j` | Move down |
| `PgUp` | Jump up one page |
| `PgDn` | Jump down one page |
| `Enter` | Resume selected session |
| `d` | Delete selected session (asks for confirmation) |
| `q` / `Esc` | Quit |

### Resuming a session

Pressing `Enter` closes the picker and launches `claude --resume <session-id>` in the session's original working directory. Because the picker uses `os.execvp` to replace its own process with `claude`, there is no TUI conflict between the two.

### Deleting a session

Press `d` on any session to delete it. You will be prompted to confirm with `y` before the session file is removed.
