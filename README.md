# BuyMacbook.co MCP Server & AI Assistant Plugin

Keyless, read-only remote **Model Context Protocol (MCP)** server (`v1.6.0`, Streamable HTTP JSON-RPC 2.0) for **Claude Code, Cursor, VS Code Copilot, Windsurf, Grok, ChatGPT, and OpenClaw**.

Give your coding agent or AI assistant live access to:
- **Local AI Mac Sizing (`check_local_ai_model`)**: 29 open-weight models (Llama 3.1/3.3, Gemma 4, DeepSeek R1/V4.1, Qwen3/3.8/4, gpt-oss 20B/120B, Nemotron 3.5 Super, Mistral 5 Nano/Medium 3.5, Muse Spark Open 816B, Kimi K3) mapped to exact Apple Silicon unified memory tiers (16GB to 512GB), **primary-source measured tok/s only** (never bandwidth guesses), Apple US BTO wait times, and cheapest in-stock new and certified refurbished MacBook Pro / Mac Studio listings across 13+ markets.
- **Live Street Prices Across 20 Countries (`find_cheapest_macbook`, `match_macbook`)**: Real-time pricing across US, GB, CA, DE, FR, NL, ES, IT, AU, BE, AT, CH, IE, SE, DK, NO, PL, PT, FI, and NZ covering MacBook Air, MacBook Pro, Mac Studio, Mac mini, and iMac.
- **Business, Team & Student Equipment Budgets (`macbook_budget`, `mac_trade_in_net_cost_calculator`)**: Company equipment allowances, Section 179 / EU VAT business invoice estimates (US, GB, DE, NL, FR), and live cash trade-in offsets.
- **Workstation Bundle Builder (`build_macbook_bundle`, `mac_spec_configurator`)**: Pairs exact RAM/SSD configs with verified Thunderbolt/USB-C docks, 4K/5K monitors, GaN power, and macOS software.
- **Used Mac Fair-Price & Windows-to-Mac Checks (`check_used_macbook`, `check_move_from_windows`)**: Private-seller fair market valuation with battery degradation adjustments and verified Apple Silicon app/peripheral compatibility checks.

No API key. No OAuth. Zero paid-link redirects in MCP output (every URL points cleanly to `https://buymacbook.co/...`).

---

## Quick Setup (10 Seconds, No API Key)

### Claude Code
```bash
claude mcp add --transport http buymacbook https://buymacbook.co/api/mcp/claude
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "buymacbook": {
      "url": "https://buymacbook.co/api/mcp/cursor"
    }
  }
}
```

### VS Code / GitHub Copilot (`.vscode/mcp.json`)
```json
{
  "servers": {
    "buymacbook": {
      "type": "http",
      "url": "https://buymacbook.co/api/mcp"
    }
  }
}
```

### Windsurf / Generic Streamable HTTP MCP Client
```json
{
  "mcpServers": {
    "buymacbook": {
      "serverUrl": "https://buymacbook.co/api/mcp"
    }
  }
}
```

### Grok / ChatGPT / OpenClaw
- **Canonical MCP Endpoint:** `https://buymacbook.co/api/mcp`
- **Grok Endpoint:** `https://buymacbook.co/api/mcp/grok`
- **OpenAPI 3.1 Spec:** `https://buymacbook.co/openapi.json`
- **Agent Card:** `https://buymacbook.co/.well-known/agent-card.json`
- **MCP Discovery Card:** `https://buymacbook.co/.well-known/mcp.json`
- **LLMs Index:** `https://buymacbook.co/llms.txt`

---

## Available Tools (11 Read-Only Tools)

| Tool | What It Solves |
| --- | --- |
| `check_local_ai_model` | Pick an open-weight AI model (`qwen4-35b`, `gpt-oss-120b`, `llama-3-3-70b`, `deepseek-r1-671b`, etc.), quantization, and workload (`chat`, `coding`, `agentic`, `batch`). Returns min RAM, primary-source tok/s, honest cloud/smaller-Mac verdicts, and cheapest in-stock Macs. |
| `find_cheapest_macbook` | Cheapest in-stock MacBook Air, MacBook Pro, Mac Studio, Mac mini, or iMac across 20 countries with condition filters (`new`, `refurbished`, `any`). |
| `match_macbook` | 30-second MacBook matcher by country, workload (`student`, `coding`, `video`, `everyday`), budget tier, and condition. |
| `macbook_budget` | Student budget or corporate team equipment allowance sizing with reserve buffers and optional tax. |
| `mac_trade_in_net_cost_calculator` | Net upgrade cost combining live street price, trade-in cash value, and US/UK/DE/NL/FR business tax/VAT estimates. |
| `build_macbook_bundle` | Complete MacBook + Thunderbolt/USB-C dock, external storage, sleeve, GaN charger, and macOS software bundle. |
| `mac_spec_configurator` | Exact chip, unified memory, and SSD tier sizing for coding, local LLMs, Docker, Xcode, and 4K/8K video workloads. |
| `trade_in_upgrade_calculator` | Side-by-side trade-in credit vs. direct cash buyback offset when upgrading an Intel or M1/M2/M3 Mac. |
| `check_used_macbook` | Fair-price check on a private-seller ad with battery health adjustment and comparable shop warranty pricing. |
| `check_move_from_windows` | Verifies whether specific Windows programs, files, and multi-monitor setups work natively on Apple Silicon. |
| `holiday_new_year_deals` | Active seasonal and Q1 2027 MacBook deals across 20 countries compared against historical lows. |

---

## Example Prompts to Try in Claude Code or Cursor

- *"Which MacBook Pro or Mac Studio can run Qwen4 35B or Llama 3.3 70B locally for coding, and what is the cheapest in-stock 64GB certified refurbished option in the US or Germany?"*
- *"Compare an in-stock refurbished 64GB MacBook Pro against a brand-new 24GB M5 Pro for a $2,500 Q1 developer workstation budget."*
- *"Calculate my net cost upgrading from a 16GB M1 Pro MacBook Pro to a 48GB M4 Pro in the UK with business VAT."*

---

## Open Data Feeds (CC BY 4.0)

- **Local AI Model-to-Mac JSON Feed:** `https://buymacbook.co/feeds/local-ai-models.json`
- **Local AI Model-to-Mac Markdown Table:** `https://buymacbook.co/feeds/local-ai-models.md`
- **Interactive Local AI Finder:** https://buymacbook.co/run-ai-locally
- **In-Stock Macs by Memory Tier (36GB to 512GB):** https://buymacbook.co/macs-in-stock
- **Mac mini vs. Mac Studio Live Comparer:** https://buymacbook.co/mac-mini-vs-mac-studio
- **Full Open Benchmark Repo (CSV/JSON):** https://github.com/founden-bot/macbook-january-2027-price-drops
