# Nulucre MCP Server

A Model Context Protocol server for the Nulucre wallet reputation oracle. It lets AI agents score blockchain wallets on EVM, Solana, XRPL and Stellar without writing any API glue code.

All tools are read-only. They take a public wallet address and return a score. The server does not hold assets, execute transactions or interact with user wallets.

## Connect

The hosted server is a remote MCP server (Streamable HTTP):

```
https://mcp.nulucre.com/mcp
```

Add that URL as a remote server or custom connector in any MCP client that supports remote servers. No API key and no account are needed. Use through this server is rate-limited, and the limit is shared across all callers.

## Tools

| Tool | Input | What it does |
|---|---|---|
| `nulucre_score_evm` | `address` (0x…) | Scores an EVM wallet from on-chain signals such as transaction history, asset diversity and protocol engagement. |
| `nulucre_score_solana` | `address` (base58) | Scores a Solana wallet. |
| `nulucre_score_xrpl` | `address` (r…) | Scores an XRPL wallet. |
| `nulucre_score_stellar` | `address` (G…) | Scores a Stellar wallet. |
| `nulucre_cohort_list` | none | Lists the available score-snapshot cohorts with their metadata and record counts. |
| `nulucre_cohort_attestation` | `cohort` (optional) | Returns the attestation record for a cohort, including its SHA-256 hash. |

A score response includes the address, network, `score` (0–100), `status`, a `breakdown` of the individual signals and a `sanctionsCheck` field. Scores are computed from live public chain data, so two calls made minutes apart can differ slightly. See the [methodology](https://agents.nulucre.com/methodology).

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

## Production use

The connector is intended for evaluation and light use. For production, each call is paid over x402 v2 at $0.001 USDC on Base, with no account needed:

- API and docs: https://github.com/vjshaw/nulucre-agents
- x402 discovery: https://agents.nulucre.com/.well-known/x402
- OpenAPI: https://agents.nulucre.com/openapi.json

## npm package

A stdio package, `nulucre-mcp`, is also published on npm. The hosted server above is the recommended way to connect.

## Links

- Website: https://nulucre.com
- Methodology: https://agents.nulucre.com/methodology
- Support: contact@nulucre.com

## License

MIT © Nulucre Inc.
