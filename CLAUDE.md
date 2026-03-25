# GOAT Plugin Orbit — Claude Context

## What this is
GOAT SDK plugin exposing 6 Orbit Finance tools (3 read, 3 write) to AI agent frameworks — published as `goat-plugin-orbit` on npm.

## Architecture
- `src/orbit.plugin.ts` — plugin registration (entry)
- `src/orbit.service.ts` — core service (REST reads + orbit-dlmm writes)
- `src/parameters.ts` — Zod schemas for all tool inputs
- Build: `tsup` → ESM + CJS + types in `dist/`

## Tools
Read: `get_orbit_price`, `get_orbit_pool_info`, `get_orbit_quote`
Write (requires wallet): `orbit_swap`, `orbit_add_liquidity`, `orbit_remove_liquidity`

## What NOT to touch
- `dist/` — build output
- Program ID: `Fn3fA3fjsmpULNL7E9U79jKTe1KHxPtQeWdURCbJXCnM`
- CIPHER/USDC pool constant: `EoLGqHKvtK9NcxjjnvSxTYYuFMYDeWTFFyKYj1DcJyPB`

## Current status
- Compatible with Vercel AI SDK, LangChain, Eliza
- Write tools depend on `@orbitfinance/dlmm` (see `../dlmm-sdk/`)
- Publish: `tsup && npm publish`
