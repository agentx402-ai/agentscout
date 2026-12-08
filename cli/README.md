# @agentscout/cli

The command-line client and MCP server for
[AgentScout](https://github.com/agentx402-ai/agentscout) — an agent-native web
**read / extract / crawl** service paid per fetch over [x402](https://x402.org).

No setup: AgentScout mints and manages a local wallet for you on first run and defaults to the
hosted service. Just run a command:

```bash
npx @agentscout/cli quote https://example.com          # free price probe (no spend)
agentscout read https://example.com                    # → clean markdown (paid per fetch)
agentscout extract https://example.com --schema ./schema.json
agentscout crawl https://example.com --max-pages 10
agentscout crawl status <jobId>                        # resume a long crawl
agentscout crawl artifact <jobId> <key> [--out FILE]   # fetch one crawl artifact
```

Prefer to bring your own wallet? Set `AGENTSCOUT_PRIVATE_KEY=0x…`; set `AGENTSCOUT_ENDPOINT` to
point at a different service.

No wallet set? AgentScout mints and manages a local wallet on first use (a `0600` keystore under
`~/.agentscout`) and prints its address — fund that address with USDC on Base, then retry.

## Two ways to pay (auto-detected)

- **Wallet-as-payer** (default): a signable wallet pays each fetch inline via x402 and is itself the
  identity. The auto-provisioned wallet uses this.
- **Account-key** (the paying wallet is separate from the account): an opaque `ak_…` bearer token
  is the identity and fetches debit **prepaid credits** funded out-of-band via AgentKV.

```bash
# With an account key that already holds credits:
# AGENTSCOUT_ACCOUNT_KEY comes from your secret manager or shell profile
agentscout read https://example.com                    # debits the account's prepaid credits
```

To add credits to the account:

```bash
# A person runs this. The account key and any payer key come from your environment or a
# secret manager; never type them into a command.
# A key entered in the plugin settings is not in your shell: load it there first.
AGENTKV_ACCOUNT_KEY="${AGENTSCOUT_ACCOUNT_KEY:?set AGENTSCOUT_ACCOUNT_KEY first}" \
AGENTKV_ENCRYPTION_KEY="0x$(openssl rand -hex 32)" \
  npx -y @agentkv/cli account fund 5    # whole dollars, minimum 1
```

The paying wallet is `AGENTKV_PAYER_KEY` if set, else `AGENTKV_PRIVATE_KEY`, else your local AgentKV
wallet. To see its address, run the same command with `account show` in place of `account fund 5`
(`payerAddress`), and send it USDC on Base first. With no wallet yet, a person (not an agent) can generate a key with
`npx -y @agentkv/cli wallet new`. It prints the key and saves nothing, so set it as
`AGENTKV_PAYER_KEY` from a shell profile or secret manager before funding.
The command requires an encryption key even though funding encrypts nothing: never store data with
the throwaway one above.

An agent with Coinbase Wallet MCP can fund AgentScout's local wallet, or pay the API directly:
see [Using Coinbase Wallet MCP](https://github.com/agentx402-ai/agentscout#using-coinbase-wallet-mcp).

Account-key mode is selected when `AGENTSCOUT_ACCOUNT_KEY` is set (or a stored `account.json`
exists and no `AGENTSCOUT_PRIVATE_KEY` is set); an explicit `AGENTSCOUT_PRIVATE_KEY` keeps wallet
mode.

## Publisher tolls

Some publishers charge a per-fetch **toll** on top of the base price. `--max-toll-usd N` caps the
real-USDC toll the fetch will front (also settable as the `AGENTSCOUT_MAX_TOLL_USD` default; an
explicit `--max-toll-usd` overrides it). Tolls are **wallet-mode only** — an `ak_` account-key
caller cannot front a real-USDC toll, so setting one in account-key mode fails fast
(`tolls_require_x402`) before any request is issued.

## Configuration

Secrets come from the environment only — never the config file.

| Variable | Description |
|----------|-------------|
| `AGENTSCOUT_PRIVATE_KEY` | Wallet key (hex). Unset → a local wallet is auto-provisioned on first use. |
| `AGENTSCOUT_ACCOUNT_KEY` | `ak_…` bearer token — selects account-key mode. |
| `AGENTSCOUT_ENDPOINT` | Service URL; defaults to `https://api.agentx402.ai`. |
| `AGENTSCOUT_NETWORK` | `eip155:8453` (Base mainnet, default) or `eip155:84532` (Base Sepolia). |
| `AGENTSCOUT_MAX_SPEND_USD` | Per-fetch USD spend cap. A malformed value fails closed. |
| `AGENTSCOUT_MAX_SESSION_SPEND_USD` | Cumulative, instance-lifetime USD cap (opt-in). |
| `AGENTSCOUT_MAX_TOLL_USD` | Default publisher-toll cap (USD, wallet mode only). Overridden per call by `--max-toll-usd`. |
| `AGENTSCOUT_HOME` | Base dir for the local keystore/config (default `~/.agentscout`). |

## MCP server

`agentscout mcp` runs an MCP server over stdio exposing `scout_read`, `scout_extract`, and
`scout_crawl` (the three paid fetch verbs), plus the free `scout_quote` (price a fetch before
spending) and `scout_crawl_status` (resume a long crawl by `jobId`), to Claude Desktop / Code /
Cursor and any MCP client.

The paid verbs are annotated as **state-changing** (never `readOnlyHint`) so a client knows to
prompt a human before spending; `scout_quote` and `scout_crawl_status` are read-only. The wallet /
account key is scrubbed from the server's own environment at startup so an agent-controlled child
process can never read it back.

See the [monorepo README](https://github.com/agentx402-ai/agentscout#readme) for the SDK and the
Claude plugin.

## License

[MIT](./LICENSE)
