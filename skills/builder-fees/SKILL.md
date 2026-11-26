---
name: builder-fees
description: Configure and explain the Hyperliquid builder fee a Hypr Markets terminal earns on each trade, and check the wallet that receives it. Use when the user asks how their terminal makes money or wants to set or change fees.
---

# Builder fees

A builder fee is a small fee each Hyperliquid order pays to the builder wallet that routed it, on top of Hyperliquid's own fees.

## Fields

- `fees.feeTenthsBp`: the fee in tenths of a basis point. 10 = 1 bp = 0.01% of the trade value, so 20 = 2 bp. Perps allow up to 100 (10 bp).
- `fees.builderAddress`: the wallet that receives the fee. It must be a wallet the person controls. Ask for it; never invent one.

## Steps

1. Ask the person for their builder wallet address and the fee they want.
2. `update_config` with `{"changes": {"fees": {"builderAddress": "0x...", "feeTenthsBp": 20}}}`.
3. `check_builder_wallet` to confirm the wallet can receive fees on Hyperliquid.
4. Read the values back with `get_config` (`section: "fees"`) and repeat them to the person exactly as returned.
5. `get_status` shows the effective fee recipient for the terminal's plan.

## What to tell the person

- Fees accrue unclaimed on Hyperliquid and are claimed later with the builder wallet's own key. You cannot claim them.
- Each trader approves the fee once, in the terminal, with their own signature.
- On a published terminal, changing the builder wallet or raising the fee always needs the person's approval.
