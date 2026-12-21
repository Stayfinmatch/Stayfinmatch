# Stefan Kachevskii (`Stayfinmatch`) — SK Data Labs

[![Combined npm Downloads](https://img.shields.io/badge/Total_npm_Downloads-11%2C435-cb3837?style=for-the-badge&logo=npm&logoColor=white)](https://www.npmjs.com/~skdatalabs)
[![SKVerity ERC-8004](https://img.shields.io/badge/Base_ERC--8004-%231234430_SKVerity-8b5cf6?style=for-the-badge)](https://kyb.skdatalabs.com/packs)
[![SKArbitra ERC-8004](https://img.shields.io/badge/Base_ERC--8004-%231234420_SKArbitra-10b981?style=for-the-badge)](https://trade.skdatalabs.com)
[![x402 v2 Multi-Chain](https://img.shields.io/badge/x402_v2-Base_%7C_Solana_%7C_Arbitrum_%7C_Polygon-0284c7?style=for-the-badge)](https://api.skdatalabs.com/.well-known/x402.json)

Zero-dependency pre-execution security firewalls, official B2B regulatory & buying-trigger datasets (**46 government & cloud registries**), and **100% zero-custody** agentic market intelligence (**0 private keys ever accepted or stored**).

## Open-Source npm Packages & Live Download Telemetry

| Package | Architecture & Security Scope | Latest | Live npm Downloads |
| :--- | :--- | :--- | :--- |
| [`skdatalabs-b2b-mcp`](https://github.com/Stayfinmatch/skdatalabs-b2b-scrapers-mcp) | 46 Official B2B Registries, FMCSA/Form D CSVs & 9-Chain KYB MCP | [![npm version](https://img.shields.io/npm/v/skdatalabs-b2b-mcp?color=0ea5e9&label=v)](https://www.npmjs.com/package/skdatalabs-b2b-mcp) | [![total downloads](https://img.shields.io/npm/dt/skdatalabs-b2b-mcp?color=10b981&label=total)](https://www.npmjs.com/package/skdatalabs-b2b-mcp) [![monthly downloads](https://img.shields.io/npm/dm/skdatalabs-b2b-mcp?color=6366f1&label=month)](https://www.npmjs.com/package/skdatalabs-b2b-mcp) |
| [`skarbitra-mcp`](https://github.com/Stayfinmatch/polymarket-kalshi-arbitrage-bot-template) | Zero-Custody Polymarket CLOB V2 (pUSD), NegRisk Arb & Audited Swap MCP | [![npm version](https://img.shields.io/npm/v/skarbitra-mcp?color=0ea5e9&label=v)](https://www.npmjs.com/package/skarbitra-mcp) | [![total downloads](https://img.shields.io/npm/dt/skarbitra-mcp?color=10b981&label=total)](https://www.npmjs.com/package/skarbitra-mcp) [![monthly downloads](https://img.shields.io/npm/dm/skarbitra-mcp?color=6366f1&label=month)](https://www.npmjs.com/package/skarbitra-mcp) |
| [`solana-agent-preflight-guard`](https://github.com/Stayfinmatch/solana-agent-preflight-guard) | Zero-Dep Solana SPL & Token-2022 Binary TLV Firewall + x402 Spend Guard | [![npm version](https://img.shields.io/npm/v/solana-agent-preflight-guard?color=0ea5e9&label=v)](https://www.npmjs.com/package/solana-agent-preflight-guard) | [![total downloads](https://img.shields.io/npm/dt/solana-agent-preflight-guard?color=10b981&label=total)](https://www.npmjs.com/package/solana-agent-preflight-guard) [![monthly downloads](https://img.shields.io/npm/dm/solana-agent-preflight-guard?color=6366f1&label=month)](https://www.npmjs.com/package/solana-agent-preflight-guard) |
| [`plugin-skarbitra`](https://github.com/Stayfinmatch/plugin-skarbitra) | Official Zero-Custody ElizaOS v2 Market-Intel & Unsigned Calldata Plugin | [![npm version](https://img.shields.io/npm/v/plugin-skarbitra?color=0ea5e9&label=v)](https://www.npmjs.com/package/plugin-skarbitra) | [![total downloads](https://img.shields.io/npm/dt/plugin-skarbitra?color=10b981&label=total)](https://www.npmjs.com/package/plugin-skarbitra) [![monthly downloads](https://img.shields.io/npm/dm/plugin-skarbitra?color=6366f1&label=month)](https://www.npmjs.com/package/plugin-skarbitra) |
| [`n8n-nodes-skdatalabs`](https://www.npmjs.com/package/n8n-nodes-skdatalabs) | Verified B2B Registries & 9-Chain Stablecoin/IBAN KYB Nodes for n8n | [![npm version](https://img.shields.io/npm/v/n8n-nodes-skdatalabs?color=0ea5e9&label=v)](https://www.npmjs.com/package/n8n-nodes-skdatalabs) | [![total downloads](https://img.shields.io/npm/dt/n8n-nodes-skdatalabs?color=10b981&label=total)](https://www.npmjs.com/package/n8n-nodes-skdatalabs) [![monthly downloads](https://img.shields.io/npm/dm/n8n-nodes-skdatalabs?color=6366f1&label=month)](https://www.npmjs.com/package/n8n-nodes-skdatalabs) |

## Modular 3-Worker Production Architecture

| Suite | Focus | Streamable-HTTP MCP | Live Endpoint |
| :--- | :--- | :--- | :--- |
| **SKVerity (`kyb`)** | 9-chain USDT/USDC Freeze, `$0.01` OFAC SDN Screen, ISO-13616 IBAN/VIES BEC Firewall & Starknet/EVM/Solana preflight | `https://kyb.skdatalabs.com/mcp/kyb` | [kyb.skdatalabs.com](https://kyb.skdatalabs.com/packs) |
| **SK Data Labs (`b2b`)** | 46 official B2B registries, USDOT FMCSA Freight Brokers & SEC Form D Startups (`$5` 500-Credit Pack & `$49` CSV Vault) | `https://b2b.skdatalabs.com/mcp/b2b` | [b2b.skdatalabs.com](https://b2b.skdatalabs.com/packs) |
| **SKArbitra (`trade`)** | `$0.00` public Polymarket CLOB V2 (`pUSD`) unsigned order templates, NegRisk arbitrage & router-allowlist DEX quotes | `https://trade.skdatalabs.com/mcp` | [trade.skdatalabs.com](https://trade.skdatalabs.com) |
