# claude-statusline

A feature-rich statusline script for [Claude Code](https://claude.ai/code) that displays model info, context window usage, thinking mode, and API usage limits — all in a single compact line.

![statusline preview](https://img.shields.io/badge/Claude-statusline-0099ff)

## Features

- **Model name** — shows the active Claude model
- **Working directory & git branch** — current project context
- **Context window bar** — visual progress bar with color thresholds (green → yellow → red)
- **Thinking mode indicator** — shows whether extended thinking is on or off
- **5-hour usage bar** — current rate-limit window utilization with reset time
- **7-day usage bar** — weekly utilization with reset date
- **Extra usage** — shows spend vs. limit when extra usage is enabled
- **Caching** — API usage data is cached for 60 seconds to avoid rate-limiting the status endpoint
- **Cross-platform** — works on macOS (BSD date, Keychain) and Linux (GNU date, credentials file, GNOME Keyring)

## Preview

```
Claude Sonnet 4.6 | myproject@feat/my-branch | ●●○○○ 32% | thinking: Off | 5h ●●○○○○ 28% @3:00pm | 7d ●○○○○○ 12% @mar 14
```

## Requirements

- `bash` 4+
- `jq`
- `curl`
- Claude Code CLI

## Installation

1. Copy `statusline-command.sh` to your Claude config directory:

```bash
cp statusline-command.sh ~/.claude/statusline-command.sh
chmod +x ~/.claude/statusline-command.sh
```

2. Configure Claude Code to use it. Add to `~/.claude/settings.json`:

```json
{
  "statusCommand": "~/.claude/statusline-command.sh"
}
```

Or run the setup via Claude Code:

```
/statusline-setup
```

3. Restart Claude Code — the statusline will appear at the bottom of your session.

## How It Works

Claude Code pipes a JSON blob to the script on each update. The script parses:

- `model.display_name` — model name
- `context_window.*` — token usage and window size
- `cwd` — current working directory (also used for git branch detection)

Usage limit data (5h/7d) is fetched from the Anthropic OAuth usage API using your existing Claude Code credentials. Results are cached to `/tmp/claude/statusline-usage-cache.json` for 60 seconds.

### Credential Resolution Order

1. `$CLAUDE_CODE_OAUTH_TOKEN` env var
2. macOS Keychain (`Claude Code-credentials`)
3. `~/.claude/.credentials.json` (Linux)
4. GNOME Keyring via `secret-tool` (Linux)

## Color Scheme

Context window bar thresholds:

| Usage | Color |
|-------|-------|
| ≤ 40% | Green |
| > 40% | Yellow |
| > 50% | Red |

Usage limit bars (5h/7d):

| Usage | Color |
|-------|-------|
| < 50% | Green |
| ≥ 50% | Orange |
| ≥ 70% | Yellow |
| ≥ 90% | Red |

Colors use ANSI 24-bit RGB and are tuned to match oh-my-posh themes.

## License

MIT
