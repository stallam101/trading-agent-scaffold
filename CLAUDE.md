# Trading Agent Scaffold

## Project Structure

- `brain/` — persistent agent state (strategy, portfolio, watchlist, logs)
- `.claude/commands/trader.md` — the `/trader` skill definition

## Setup Required

Before running `/trader`, update these placeholders in `.claude/commands/trader.md`:
- `<ABSOLUTE_PATH_TO>` → absolute path to this repo's `brain/` directory
- All `[BRACKETED]` values → your risk parameters

## MCP Servers Expected

- A brokerage MCP (Robinhood, Alpaca, IBKR, etc.)
- Optional: notification MCP (Telegram, Slack, etc.)

## Brain Files

| File | Edit? | Agent writes? |
|------|-------|---------------|
| `strategy.md` | Yes — fill in your rules | No |
| `portfolio.md` | Seed with current positions | Yes — updates after trades |
| `watchlist.md` | Seed with candidates | Yes — updates confidence |
| `_log.md` | No | Yes — append only |
| `trades/` | No | Yes — auto-created per day |
| `market/` | Optional | Yes — research notes |

## Running the Agent

- `/trader` — full run (news + portfolio check + decisions)
- `/trader pulse` — fast check (stop-losses only, no news)
- `/trader <instruction>` — targeted run with specific instruction
