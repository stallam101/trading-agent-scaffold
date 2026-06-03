# Trading Agent Scaffold

An autonomous trading agent built on [Claude Code](https://claude.ai/code) with a brokerage MCP server. Plug in your strategy, broker, and notification channel — the operating layer is already wired.

> **Disclaimer:** This is for educational and personal use only. Automated trading involves significant financial risk. Never deploy with capital you cannot afford to lose. This scaffold does not constitute financial advice.

---

## What This Is

A Claude Code skill (`/trader`) that acts as a disciplined fund manager:

- Reads your persistent **brain** (strategy, live positions, watchlist)
- Ingests market news relevant to your holdings
- Checks stop-losses and drawdown limits on every run
- Reasons about new positions using your defined framework
- Executes trades via your broker's MCP server
- Notifies you via your preferred channel (Telegram, Slack, etc.)
- Writes back to the brain so context persists across runs

The agent is **stateless per session** but maintains state through the `brain/` directory.

---

## Prerequisites

1. **[Claude Code](https://claude.ai/code)** — the Claude CLI (or desktop app)
2. **A brokerage MCP server** — see [MCP options](#brokerage-mcp-servers) below
3. **Optional:** A notification MCP server (Telegram, Slack, etc.) for alerts

---

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/your-username/trading-agent-scaffold.git
cd trading-agent-scaffold
```

### 2. Configure your brokerage MCP

Add your broker's MCP server to Claude Code's settings. In `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "your-broker": {
      "type": "http",
      "url": "https://your-broker-mcp-endpoint"
    }
  }
}
```

Or for a local MCP server:

```json
{
  "mcpServers": {
    "your-broker": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "your-broker-mcp-package"]
    }
  }
}
```

See [Brokerage MCP Servers](#brokerage-mcp-servers) below for known options.

### 3. (Optional) Configure notifications

Add a notification MCP to `~/.claude/settings.json`. Example with Telegram:

```json
{
  "mcpServers": {
    "telegram": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "mcp-telegram"],
      "env": {
        "TELEGRAM_BOT_TOKEN": "your-bot-token"
      }
    }
  }
}
```

### 4. Install the /trader skill

Copy the skill to Claude Code's commands directory:

```bash
cp .claude/commands/trader.md ~/.claude/commands/trader.md
```

Or install it project-local (only active when Claude Code is opened in this directory):

```bash
# Already in place — just open Claude Code from this directory
```

### 5. Configure the skill

Edit `.claude/commands/trader.md` and replace all placeholder values:

- `<ABSOLUTE_PATH_TO>/brain/` → absolute path to your `brain/` directory (e.g. `/Users/you/trading-agent-scaffold/brain/`)
- `[YOUR_STOP_LOSS]` → your stop-loss % (e.g. `12`)
- `[YOUR_MAX_DRAWDOWN]` → max portfolio drawdown before halt (e.g. `20`)
- `[YOUR_MAX_POSITIONS]` → max concurrent positions (e.g. `6`)
- `[YOUR_MAX_DEPLOYMENT]` → max % of portfolio deployed (e.g. `85`)
- `[SMALL_TRADE_THRESHOLD]` / `[LARGE_TRADE_THRESHOLD]` → thresholds for auto vs. approval
- Replace broker MCP tool names with your broker's actual tool names
- Replace news sources and analyst accounts with ones relevant to your thesis

### 6. Fill in your brain

Edit the files in `brain/`:

| File | What to fill in |
|------|----------------|
| `brain/_index.md` | Your top-level thesis summary |
| `brain/strategy.md` | Your full strategy: universe, sizing rules, risk limits |
| `brain/portfolio.md` | Your current positions (keep this up to date) |
| `brain/watchlist.md` | Candidates you're watching with thesis notes |

### 7. Run the agent

```
/trader
```

Or a fast pulse check (skip news, check stop-losses only):

```
/trader pulse
```

Or with a specific instruction:

```
/trader check if NVDA still fits thesis after today's earnings
```

---

## Brokerage MCP Servers

| Broker | MCP Server | Notes |
|--------|-----------|-------|
| Robinhood | [Robinhood Agentic MCP](https://agent.robinhood.com/mcp/trading) | HTTP MCP, authenticate via RH app |
| Alpaca | [alpaca-mcp](https://github.com/alpacahq/alpaca-mcp) | Paper + live trading |
| Interactive Brokers | [ibkr-mcp](https://github.com/ibkr-mcp) | Requires TWS/Gateway running locally |
| TastyTrade | Community packages available | Search npm for `mcp-tastytrade` |

> Know of another? Open a PR.

---

## Scheduling (Optional)

Run the agent on a schedule using Claude Code's built-in `/schedule` command:

```
/schedule — run /trader pulse every weekday at 9:35 AM ET
```

Or use the `/loop` command for continuous monitoring during market hours.

---

## Brain Directory

```
brain/
├── _index.md        # Master context — read every run
├── strategy.md      # Your rules, sizing, universe
├── portfolio.md     # Live positions (agent updates this)
├── watchlist.md     # Candidates (agent updates this)
├── _log.md          # Append-only run history
├── trades/          # Per-day trade logs (auto-created)
└── market/          # Sector/theme research notes
```

**Important:** `portfolio.md`, `watchlist.md`, `_log.md`, and `trades/` are gitignored by default to keep your real positions private. Only the templates are committed.

---

## Customizing Your Strategy

The agent's behavior is entirely driven by:

1. **`brain/strategy.md`** — your rules (the agent reads this every run)
2. **`.claude/commands/trader.md`** — the operating procedure (how the agent runs)

You don't need to touch the skill file for strategy changes — just edit `strategy.md`. Edit the skill file only to change the operating procedure (e.g. add a new news source, change order flow, add a new run mode).

---

## Security Notes

- Your broker credentials are managed by the MCP server, not this repo
- Never commit `portfolio.md` with real positions to a public repo — it's gitignored by default
- The `brain/trades/` and `brain/market/` directories are also gitignored
- Review every trade the agent proposes before raising your auto-execute threshold

---

## Architecture

```
Claude Code
    │
    ├── /trader skill (.claude/commands/trader.md)
    │       │
    │       ├── Read brain/ (strategy, portfolio, watchlist)
    │       ├── WebFetch (news ingestion)
    │       ├── Broker MCP (quotes, orders)
    │       └── Notification MCP (Telegram, Slack, etc.)
    │
    └── brain/ (persistent state across runs)
```

---

## Contributing

PRs welcome for:
- New brokerage MCP integrations
- Additional run modes (options flow, sector rotation, etc.)
- Alternative brain structures for different strategies

---

## License

MIT
