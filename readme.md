# Avalanche Gem Sniper Agent with Chat Mode

This project is an autonomous **Avalanche DEX sniper bot** integrated with a **chat-based AI agent** using 0xGasless AgentKit and OpenRouter (OpenAI API). It scans Dexscreener for newly listed USDC-quoted pairs that meet specified liquidity and volume thresholds, then instructs the AI agent to perform gasless swaps automatically.  

It also provides an **interactive chat mode** for custom queries or manual trading instructions.

---

## Features

- **Autonomous Sniping**:
  - Continuously polls Dexscreener for Avalanche pairs.
  - Filters pairs based on liquidity and 1-hour trading volume.
  - Supports USDC-quoted pairs only for safety.
  - Uses 0xGasless smart accounts for gasless transactions.
  - Automatically handles token approvals and swaps.

- **Interactive Chat Mode**:
  - Ask the agent for balances, token swaps, or Dex pair info.
  - Supports free-form commands processed by the AI using OpenRouter GPT-4o-mini.
  - Chat mode runs concurrently with the sniper loop.

- **Customizable Thresholds**:
  - Liquidity threshold, 1-hour volume threshold, max slippage, and swap size can be configured via `.env`.

---

## Requirements

- Node.js >= 20 / Bun runtime
- Avalanche C-Chain wallet with some USDC for testing
- API keys for:
  - OpenRouter (`OPENROUTER_API_KEY`)
  - 0xGasless AgentKit (`PRIVATE_KEY`, `RPC_URL`, `API_KEY`)

---

## Installation

```bash
# Clone repo
git clone <repo_url>
cd agentkit-demo

# Install dependencies (using Bun)
bun install
