<div align="center">

<img src="https://bolttx.io/logo.png" width="120" alt="BoltTx Logo" />

# BoltTx

**Lightning-Fast Solana Transaction Relay**

Sub-second confirmation · Dedicated SWQoS · Native Anti-MEV

[Website](https://bolttx.io) · [Docs](https://bolttx.io/docs) · [X](https://x.com/bolttx_io)

</div>

---

## What we do

BoltTx is a high-performance transaction relay built for serious Solana traders, market makers, and infrastructure teams.

- ⚡ **Sub-second confirmation** — Ultra-low latency transaction delivery
- 🛡️ **Dedicated SWQoS** — Stake-weighted QoS slots for guaranteed throughput
- 🚫 **Native Anti-MEV** — Built-in protection against sandwich attacks
- 📊 **99%+ landing rate** — Reliable in any network condition
- 🌍 **Global infrastructure** — Single endpoint, smart routing inside

## Quick Start

```bash
curl -X POST 'https://bolttx.io/?api-key=YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{
    "jsonrpc":"2.0",
    "id":1,
    "method":"sendTransaction",
    "params":["BASE64_ENCODED_TX"]
  }'
```

Get your API key at **[bolttx.io](https://bolttx.io)**.

## Open Source

| Package | Description | Links |
|---------|-------------|-------|
| **[@bolttx/mcp-server](https://www.npmjs.com/package/@bolttx/mcp-server)** | MCP server for AI agents (Claude, Cursor, etc.) | [npm](https://www.npmjs.com/package/@bolttx/mcp-server) · [GitHub](https://github.com/BoltTx-io/bolttx-mcp-server) |

### Install MCP Server

```bash
npm install -g @bolttx/mcp-server
```

Or via your AI agent's MCP config:

```json
{
  "mcpServers": {
    "bolttx": {
      "command": "npx",
      "args": ["@bolttx/mcp-server"],
      "env": {
        "BOLTTX_API_KEY": "your_api_key"
      }
    }
  }
}
```

More SDKs coming soon.

## Resources

- 📚 [Documentation](https://bolttx.io/docs)
- 🚀 [Quick Start Guide](https://bolttx.io/docs/quickstart)
- 🔌 [API Reference](https://bolttx.io/docs/api/send)
- 🛡️ [Anti-MEV Guide](https://bolttx.io/docs/advanced/anti-mev)
- 🎯 [Best Practices](https://bolttx.io/docs/advanced/best-practices)

## Contact

- 🐦 X / Twitter: [@bolttx_io](https://x.com/bolttx_io)
- 💬 Support: [@BoltTx_Support](https://t.me/BoltTx_Support)
- ✉️ Business: contact@bolttx.io

---

<div align="center">

Built for Solana · Made for serious traders

</div>
