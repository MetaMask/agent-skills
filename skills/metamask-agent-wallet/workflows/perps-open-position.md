# Perps open position workflow

Use this workflow when the user wants to open a new perpetual position.

Reference command syntax in `references/perps.md`.

## Flow

1. Check balance and deposit if needed.
2. Quote the position.
3. Dry run.
4. Confirm with the user and open.

## Confirm symbol

If the user doesn't mention a token symbol, list available markets and confirm with the user:

```bash
mm perps markets
```

## Check balance

`--venue` defaults to `hyperliquid`. You can omit it.

```bash
mm perps balance
```

If available margin is zero or insufficient, deposit USDC before proceeding. Hyperliquid only supports deposits from Arbitrum mainnet (`eip155:42161`).

Check the user's Arbitrum balance for USDC and ETH (for gas).

```bash
mm wallet balance --chain-ids 42161
```

### No ETH and no USDC on Arbitrum

Inform the user that ETH on Arbitrum is required for gas. Without ETH, no on-chain transaction is possible. Bridge from another chain.

```bash
mm swap quote --from <TOKEN> --to ETH --amount 0.001 --from-chain-id <SOURCE_CHAIN_ID> --to-chain-id 42161
mm swap execute --quote-id "$QUOTE_ID" # quote ID from the swap quote command
```

Once the user has ETH for gas, swap or bridge to get USDC on Arbitrum.

```bash
mm swap quote --from <TOKEN> --to USDC --amount <AMOUNT> --from-chain-id <SOURCE_CHAIN_ID> --to-chain-id 42161
mm swap execute --quote-id "$QUOTE_ID" # quote ID from the swap quote command
```

### Has ETH or another token on Arbitrum (but no USDC)

Swap to USDC on Arbitrum.

```bash
mm swap quote --from <TOKEN> --to USDC --amount <AMOUNT> --from-chain-id 42161
mm swap execute --quote-id "$QUOTE_ID" # quote ID from the swap quote command
```

### Has ETH and USDC on Arbitrum

Deposit USDC directly into Hyperliquid.

```bash
mm perps deposit --amount <AMOUNT> --asset USDC
```


## Quote

Always quote before opening:

```bash
mm perps quote --symbol BTC --side long --size 0.01 --leverage 5
```

Show the user estimated entry, notional, fees, liquidation price, side, size, leverage, and venue before proceeding.

## Dry run

Preview the order before signing:

```bash
mm perps open --symbol BTC --side long --size 0.01 --leverage 5 --dry-run
```

For limit orders, include `--type limit --limit-px <price>`.

`--max-slippage-bps` is the slippage cap in basis points for IOC market pricing.

For a post-only limit order that must rest on the book, add `--tif alo` to both the quote and the open. `gtc` and `alo` need `--type limit`.

To only shrink or close an existing position, for example a take-profit style exit placed as a limit order, add `--reduce-only` and use the side opposite the position.

If the user asks for isolated or cross margin, add `--margin isolated` or `--margin cross` to the open. `mm perps quote` has no `--margin` flag. Omitting it keeps the market default. Isolated-only markets reject `cross`, and an existing position on the symbol keeps its mode, so a different `--margin` is rejected. Check `marginMode` in `mm perps positions` first.

To spread a large order over time instead of filling it at once, use `mm perps twap` with `--minutes` from 5 to 1440. Run it with `--dry-run` first, confirm with the user, and keep the returned `twapId` for `mm perps twap cancel`. See `references/perps.md`.

To ladder limit orders across a price range, use `mm perps scale` with `--total-size`, `--start-price`, `--end-price`, and `--count` from 2 to 50. Run it with `--dry-run` first and show the user every child price and size before placing. Each order must be at least $10 notional, so lower `--count` if the dry run says so. The children rest as normal limit orders: list them with `mm perps orders` and cancel one with `mm perps cancel --order-id`. See `references/perps.md`.

## Open

Remove `--dry-run` only after explicit user confirmation:

```bash
mm perps open --symbol BTC --side long --size 0.01 --leverage 5
```

Don't add `--yes` unless the user explicitly asked for unattended execution.
