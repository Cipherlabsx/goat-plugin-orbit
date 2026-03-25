# feat(plugins): add @goat-sdk/plugin-orbit

## Summary

Adds a GOAT SDK plugin for [Orbit Finance](https://cipherlabsx.com) — a standalone DLMM (Discrete Liquidity Market Maker) on Solana with a custom on-chain program.

Orbit Finance is **not a Meteora fork**. It runs its own program (`Fn3fA3fjsmpULNL7E9U79jKTe1KHxPtQeWdURCbJXCnM`) with its own account layout, independent upgrade authority, and fee distribution to protocol token stakers and NFT holders.

---

## Tools exposed (6 total)

| Tool | Type | Description |
|------|------|-------------|
| `get_orbit_price` | read | USD price + active bin ID for a pool |
| `get_orbit_pool_info` | read | Full pool metadata: TVL, volume, reserves, fee tier, bin step |
| `get_orbit_quote` | read | Swap quote — expected output, price impact, min output at 1% slippage |
| `orbit_swap` | write | Execute a swap through a DLMM pool |
| `orbit_add_liquidity` | write | Open a liquidity position across a bin range (up to 64 bins) |
| `orbit_remove_liquidity` | write | Withdraw liquidity from an existing position |

---

## Architecture

**Read tools** call the [Orbit REST API](https://orbit-dex.api.cipherlabsx.com/api/v1) — no on-chain dependency required.

**Write tools** use the `orbit-dlmm` TypeScript SDK to build and sign versioned transactions on-chain. The SDK is declared as an **optional peer dependency** — it is only dynamically imported at runtime when a write tool is invoked. Agents using only read tools have zero additional runtime dependencies.

```
@goat-sdk/plugin-orbit
  ├── Read path: fetch() → Orbit REST API → return structured data
  └── Write path: dynamic import("orbit-dlmm") → CipherDlmm.create() → build VersionedTransaction → decompile to instructions → walletClient.sendTransaction()
```

---

## Peer dependencies

```json
{
  "@goat-sdk/core": "workspace:*",
  "@goat-sdk/wallet-solana": "workspace:*",
  "@solana/web3.js": "catalog:",
  "orbit-dlmm": ">=0.1.0"  // optional — only needed for swap/liquidity tools
}
```

`orbit-dlmm` is marked optional (`peerDependenciesMeta.orbit-dlmm.optional: true`). If not installed, write tools throw a clear actionable error: `"orbit-dlmm package is required for swap operations. Install it: npm install orbit-dlmm"`.

---

## Distribution strategies (add liquidity)

Positions can be opened with six strategies:

| Strategy | Behavior |
|----------|----------|
| `uniform` | Equal weight across all bins |
| `concentrated` | Bell curve around active price |
| `skew_bid` | Weight skewed toward lower price (buy side) |
| `skew_ask` | Weight skewed toward upper price (sell side) |
| `bid_ask` | U-shaped — high at range edges, low center |
| `balanced` | Wide bell curve |

---

## Constants

| Item | Value |
|------|-------|
| Program ID | `Fn3fA3fjsmpULNL7E9U79jKTe1KHxPtQeWdURCbJXCnM` |
| API base | `https://orbit-dex.api.cipherlabsx.com/api/v1` |
| CIPHER mint | `Ciphern9cCXtms66s8Mm6wCFC27b2JProRQLYmiLMH3N` |
| CIPHER/USDC pool | `EoLGqHKvtK9NcxjjnvSxTYYuFMYDeWTFFyKYj1DcJyPB` |
| Max bins per position | 64 |

---

## Usage example (Vercel AI)

```typescript
import { orbit } from "@goat-sdk/plugin-orbit";
import { getOnChainTools } from "@goat-sdk/adapter-vercel-ai";
import { solana } from "@goat-sdk/wallet-solana";
import { openai } from "@ai-sdk/openai";
import { generateText } from "ai";
import { Connection, Keypair } from "@solana/web3.js";

const tools = await getOnChainTools({
  wallet: solana({
    connection: new Connection("https://rpc.helius.xyz/?api-key=YOUR_KEY"),
    keypair: Keypair.fromSecretKey(yourPrivateKey),
  }),
  plugins: [
    orbit({ rpcUrl: "https://rpc.helius.xyz/?api-key=YOUR_KEY" }),
  ],
});

const result = await generateText({
  model: openai("gpt-4o"),
  tools,
  maxSteps: 5,
  prompt:
    "Check the current CIPHER/USDC price on Orbit Finance " +
    "(pool EoLGqHKvtK9NcxjjnvSxTYYuFMYDeWTFFyKYj1DcJyPB), " +
    "then swap 10 USDC for CIPHER with 1% max slippage.",
});
```

---

## Files added

```
typescript/packages/plugins/orbit/
  src/
    index.ts           — plugin factory export
    orbit.plugin.ts    — OrbitPlugin class (extends PluginBase)
    orbit.service.ts   — @Tool-decorated service methods
    parameters.ts      — Zod parameter schemas
  package.json
  tsconfig.json
  tsup.config.ts       — extends treeShakableConfig
  turbo.json
  README.md
```

---

## Checklist

- [x] Plugin follows existing structure (`PluginBase`, `@Tool`, `createToolParameters`)
- [x] Read-only tools have no on-chain dependencies
- [x] Write tools use optional peer dependency with clear error message if missing
- [x] All parameters have descriptions suitable for LLM tool-calling
- [x] `sideEffects: false` set in package.json for tree-shaking
- [x] CJS + ESM + `.d.ts` + `.d.mts` all emit cleanly
- [x] `vitest run --passWithNoTests` passes (no tests yet — API is stateful/on-chain)
- [x] `orbit-dlmm` published on npm at v0.1.0
- [x] Published on npm as [`goat-plugin-orbit`](https://www.npmjs.com/package/goat-plugin-orbit) at v0.1.0 (interim unscoped name — will become `@goat-sdk/plugin-orbit` once this PR merges and Crossmint publishes from the monorepo)

---

## Related

- orbit-dlmm SDK: https://www.npmjs.com/package/orbit-dlmm
- Orbit Finance docs: https://docs.cipherlabsx.com/developers/sdk
- Program on Solana Explorer: https://explorer.solana.com/address/Fn3fA3fjsmpULNL7E9U79jKTe1KHxPtQeWdURCbJXCnM
