# Nulucre MCP Server

Model Context Protocol server for the Nulucre wallet reputation API.

Let AI agents score wallets on EVM, Stellar, XRPL, and Solana — and verify on-chain dataset integrity — without writing any API glue code.

All tools are read-only. They take a public wallet address (or a cohort name) and return data. The server does not hold assets, execute transactions or interact with user wallets.

## Hosted server (recommended)

The hosted server is a remote MCP server (Streamable HTTP):

```
https://mcp.nulucre.com/mcp
```

Add that URL as a remote server or custom connector in any MCP client that supports remote servers. No API key and no account are needed. Use through the hosted server is rate-limited, and the limit is shared across all callers.

## What it does

Nulucre scores wallets 0–100 based on on-chain signals: transaction history, asset diversity, protocol engagement, and more. This MCP server wraps those endpoints as six native tools any MCP-compatible AI agent can call.

| Tool | What it does |
|---|---|
| `nulucre_score_evm` | Score an EVM wallet (Ethereum, Base, Polygon, Arbitrum, Optimism) |
| `nulucre_score_stellar` | Score a Stellar wallet |
| `nulucre_score_xrpl` | Score an XRPL wallet |
| `nulucre_score_solana` | Score a Solana wallet |
| `nulucre_cohort_attestation` | Retrieve on-chain attestation for the baseline dataset |
| `nulucre_cohort_list` | List all available cohorts |

Each score tool takes an `address`. `nulucre_cohort_attestation` takes an optional `cohort` name. A score response includes the address, network, `score` (0–100), `status`, a `breakdown` of the individual signals and a `sanctionsCheck` field. Scores are computed from live public chain data, so two calls made minutes apart can differ slightly. See the [methodology](https://agents.nulucre.com/methodology).

## Sanctions screening

| Chain | Coverage |
|---|---|
| EVM, Solana, XRPL | The address is checked for a direct match against the U.S. Treasury OFAC SDN list, refreshed daily. A listed address scores 0 and returns `BLACKLISTED`. |
| Stellar | **Not covered.** The OFAC SDN list has no Stellar address type, so Stellar results report `sanctionsCheck` as `UNCHECKED` and say why. |

Limits:

- Exact address matching only. It does not trace funds or identify indirect exposure.
- OFAC states that its address listings are not likely to be exhaustive.
- If the list is unavailable or stale, the result says `UNCHECKED` rather than `CLEAR`.
- Results are informational and are not legal or compliance advice.

## Quick start

### With Claude Desktop / Claude Code

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "nulucre": {
      "command": "npx",
      "args": ["-y", "nulucre-mcp"]
    }
  }
}
```

Then restart Claude and ask: "What's the reputation score for 0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045?"

### With any MCP client

```bash
npx nulucre-mcp
```

The server communicates over stdio following the MCP 1.0 spec.

**Note on the npm package:** it calls the legacy API, and the XRPL, Solana and Stellar lookups there may return an error because those legacy routes have been retired. Use the hosted server above for all four chains.

## Install

```bash
npm install nulucre-mcp
# or
npm install -g nulucre-mcp
```

Requires Node.js ≥ 18.

## Pricing

**Hosted server:** free to try, rate-limited.

**Production:** each call is paid over x402 v2 at $0.001 USDC on Base, with no account needed. Details and endpoints: https://github.com/vjshaw/nulucre-agents · discovery: https://agents.nulucre.com/.well-known/x402

**npm package (legacy API):** the first 10 EVM calls per day are free. Additional calls and all Stellar / XRPL / Solana calls use x402 micropayments — the agent pays automatically with no API key required.

## On-chain attestation

The baseline 96-wallet dataset is cryptographically attested on four independent chains:

| Chain | Transaction |
|---|---|
| Stellar | 42549703… |
| XRPL | 26DAF179… |
| Solana | JxH1jfjQ… |
| Base | 0b2f6984… |

SHA-256: `111456014ae197486be3f5013fd04e4acbf1f4f251be843a8328db2dd4857746`

Call `nulucre_cohort_attestation` from any agent to verify this hash against all four chains in one step.

## Privacy

See the [privacy policy](https://github.com/vjshaw/nulucre-mcp/blob/main/PRIVACY.md).

## Links

- Website: https://nulucre.com
- Verification page: https://nulucre.com/verify.html
- API docs: https://oracle.nulucre.com
- API and endpoints: https://github.com/vjshaw/nulucre-agents
- Methodology: https://agents.nulucre.com/methodology
- npm: https://www.npmjs.com/package/nulucre-mcp
- Contact: contact@nulucre.com

## License

MIT © Nulucre Inc.
