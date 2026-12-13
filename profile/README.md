# Raze

**Raze ([raze.bot](https://raze.bot)) is a developer API for crypto apps: multi-chain market data over REST, WebSocket and SSE, unsigned swap transactions on Solana and EVM chains, and a token-launch API, with one API key.**

[Website](https://raze.bot) · [Docs](https://docs.raze.bot) · [Pricing and API key](https://raze.bot/pricing) · [Status](https://raze.bot/status) · [X @razedotbot](https://x.com/razedotbot) · [Discord](https://discord.com/invite/RNK5v92XpB) · [Telegram](https://t.me/razesolana)

## The APIs

| API | What it does | Docs |
| --- | --- | --- |
| **Market data** (`api.raze.bot`, `wss://api.raze.bot/ws`) | Tokens, trades, OHLCV candles, holders, top traders, wallets and PnL, launchpad boards, trending and a screener, on Solana, Ethereum, BNB Chain, Base, Robinhood Chain, Arc, X Layer, Monad and Elysium. REST snapshots, live over WebSocket or SSE. | [Overview](https://docs.raze.bot/get-started) |
| **Swap router** (`router.raze.bot`) | Quotes and **unsigned** swap transactions on Solana and seven EVM chains, with your own platform fee. You sign and send. | [Router](https://docs.raze.bot/router/overview) |
| **Token launch** (`router.raze.bot/launch`) | Unsigned launch transactions on pump.fun, Raydium LaunchLab, Meteora, Four.meme, Flap, Clanker, nad.fun, Uniswap and more: the create and the first buys from several wallets. | [Launch](https://docs.raze.bot/launch/overview) |

## Open source

| Repository | What it is |
| --- | --- |
| [`trade-ui`](https://github.com/razedotbot/trade-ui) | Self-hosted trading terminal for the Raze API: launchpads, charts, swaps and a launch bundler. Wallets stay encrypted on your own machine. |
| [`raze-charts`](https://github.com/razedotbot/raze-charts) | Dependency-free TypeScript charting library (`npm i @razedotbot/charts`): realtime financial charts, indicators and a React adapter. |

## Use Raze with AI

The docs are readable by AI tools: [`llms.txt`](https://docs.raze.bot/llms.txt), [`llms-full.txt`](https://docs.raze.bot/llms-full.txt), every page as Markdown, and a hosted MCP server at `https://docs.raze.bot/mcp` for Cursor, Claude Code and VS Code. See [Use Raze with AI](https://docs.raze.bot/get-started/ai).
