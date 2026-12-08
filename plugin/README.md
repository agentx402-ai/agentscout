# AgentScout Claude plugin

A [Claude Code](https://docs.claude.com/en/docs/claude-code) plugin that gives agents
x402-paid access to the live web — exposed as five MCP tools: `scout_read` (a URL to clean
markdown), `scout_extract` (a URL to structured JSON against a schema), `scout_crawl` (walk a
site to a results manifest), the free `scout_quote` (price a fetch before spending), and the
free `scout_crawl_status` (resume a long crawl by `jobId`). Fetches are paid per call in USDC
via x402 — wallet-native by default, with an opt-in account-key (`ak_` bearer) mode where a separate
wallet pays. Scout content is **not** encrypted (it is public web data).

> **Prerequisite:** the plugin runs `npx -y @agentscout/cli mcp`, so [`@agentscout/cli`](../cli)
> must be resolvable via `npx`. It is published to npm, so `npx` fetches it on first use — no local
> checkout required (the local-checkout method below is only for development).
>
> **Windows:** `.mcp.json` uses `"command": "npx"`. Claude Code's MCP launcher resolves the
> `npx.cmd` shim on Windows automatically, so this works as-is. Other MCP clients that spawn the
> command naively (`child_process.spawn("npx", …)` without `shell: true`) throw `ENOENT` on
> Windows, since only `npx.cmd` exists on `PATH`. If you wire this server into such a client,
> set the command to `npx.cmd` (or `cmd /c npx`) there.

## Install

**1. Add the marketplace and install the plugin** — run these in Claude Code:

```text
/plugin marketplace add agentx402-ai/claude-plugins
/plugin install agentscout@agentx402
```

<details>
<summary>From a local checkout (for development)</summary>

```bash
git clone https://github.com/agentx402-ai/agentscout
cd agentscout && npm ci && npm run build
claude --plugin-dir ./plugin/agentscout
```

</details>

**2. Enter credentials when prompted.** On install, Claude Code asks for the plugin's config and
threads it into the MCP server for you — **no shell environment variables to set**:

| Prompt | Required | Notes |
|--------|----------|-------|
| Wallet private key | No | Optional — leave blank and AgentScout mints + manages a local wallet on first use. To bring your own: an EVM hex key, masked + stored in your OS keychain |
| Account key | No | An `ak_…` bearer token for account-key (credit) mode; funded out-of-band via AgentKV. Mutually exclusive with a wallet key |
| AgentScout endpoint | No | Defaults to `https://api.agentx402.ai` (the hosted service) |
| Network | No | `eip155:8453` (Base mainnet, default) or `eip155:84532` (Base Sepolia testnet) |
| Max per-operation spend (USD) | No | refuses any single fetch costing more than this; leave empty for no per-op cap |
| Max session spend (USD) | No | refuses further fetches once cumulative spend across the whole MCP session exceeds this; leave empty for no session cap |
| Max publisher toll (USD) | No | caps the publisher toll on a paid fetch; wallet mode only (rejected in account-key mode) |

Don't have a wallet? Leave "Wallet private key" blank — AgentScout mints and manages a local
wallet on first use — then fund the address it prints (step 4).
To change any of these later, run `/plugin` and reconfigure the `agentscout` plugin.

**3. Verify it loaded:**

```text
/mcp
```

You should see the `agentscout` server **connected** with its five tools.

**4. Fund the payer.** In **wallet mode**, send USDC on Base to the address `scout_wallet_address` reports
(an agent with Coinbase Wallet MCP can do this); reads, extracts, and crawls are then paid
inline per fetch via x402. In **account-key mode**, AgentScout has no deposit route of its own: add
credits with `agentkv account fund`, as shown in [Account-key mode and
funding](https://github.com/agentx402-ai/agentscout#account-key-mode-the-paying-wallet-is-separate).

> **Account-key mode.** When the wallet that pays should be separate from the account, AgentScout
> supports an opt-in **account-key** mode (an `ak_…` bearer token identifies the account, funded
> by any signing wallet through AgentKV). In that mode publisher tolls cannot be fronted, so
> `max_toll_usd` is refused client-side (`tolls_require_x402`) before any request is issued. See
> the skill's **Account-key mode & funding** section for setup.

See the [skill](./agentscout/skills/agentscout/SKILL.md) for the full tool reference, pricing,
spend-cap guidance, account-key setup, and the resumable-crawl pattern.

## Layout

- [`agentscout/`](./agentscout) — the plugin:
  [`.claude-plugin/plugin.json`](./agentscout/.claude-plugin/plugin.json) (manifest + config
  schema), [`.mcp.json`](./agentscout/.mcp.json) (MCP server wiring), and the
  [skill](./agentscout/skills/agentscout/SKILL.md).
- The plugin is published through the shared **agentx402 marketplace**
  ([`agentx402-ai/claude-plugins`](https://github.com/agentx402-ai/claude-plugins)), which
  references this directory by `git-subdir`. This repo carries no marketplace manifest of its own.

## License

[MIT](../LICENSE)
