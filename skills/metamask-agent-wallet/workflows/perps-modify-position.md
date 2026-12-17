# Perps Modify Position Workflow

Use this workflow when the user wants to modify leverage, margin mode, take-profit, stop-loss, or isolated margin on an existing position.

Reference command syntax in `references/perps.md`.

## Flow

1. Check open positions.
2. Dry run the modification.
3. Confirm with the user and modify.

## Confirm Symbol

If the user does not mention a token symbol, list open positions and confirm with the user:

```bash
mm perps positions
```

## Check Positions

`--venue` defaults to `hyperliquid`. It can be omitted.

```bash
mm perps positions
```

## Dry Run

Preview the modification before executing:

```bash
mm perps modify --symbol BTC --leverage 10 --dry-run
mm perps modify --symbol ETH --tp 3000 --sl 2000 --dry-run
mm perps modify --symbol BTC --isolated-margin 100 --dry-run
```

At least one of `--leverage`, `--tp`, `--sl`, or `--isolated-margin` must be provided. `--margin cross` or `--margin isolated` can only be passed with `--leverage`, and cannot change the mode of an open position.

## Isolated Margin

Check `marginMode` in `mm perps positions` first. `--isolated-margin` only works on isolated positions. Pass a positive USDC amount to add margin or a negative amount to remove it. A `strictIsolated` market only allows adding. A refused adjustment comes back as a row with `status: rejected` and an `error` instead of failing the command, so check every row in the output.

## Modify

Remove `--dry-run` only after explicit user confirmation:

```bash
mm perps modify --symbol BTC --leverage 10
mm perps modify --symbol ETH --tp 3000 --sl 2000
mm perps modify --symbol BTC --isolated-margin 100
```

Do not add `--yes` unless the user explicitly asked for unattended execution.
