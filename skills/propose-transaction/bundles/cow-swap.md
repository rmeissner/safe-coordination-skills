# Bundle: CoW Swap order

Use for swapping one token for another from the Safe. The Safe pre-signs a CoW order on chain; CoW's solvers settle it later, at or above the minimum.

## When

- **Any ERC-20 pair CoW quotes**, including aTokens: sell aGnoWXDAI for aGnoEURe directly instead of withdraw, swap, supply. Try the direct pair first; fall back to the underlying tokens only if CoW returns no quote.
- **Not the native token:** CoW sells ERC-20s only. Wrap first (for example `deposit()` on WXDAI/WETH with `value`) as an earlier call in the same bundle.
- **Networks:** mainnet (1) and Gnosis Chain (100). `cow-order` rejects other chains.

## Steps

1. **Amount:** take the `raw` balance from `safe-info` (or the amount the user named). For an aToken, the balance grows every block; selling the balance at proposal time leaves a little interest behind, which is fine.
2. **Ask** for the slippage if the user didn't give one (default 100 bps), and for the deadline if signing may take long.
3. **Create the order:** use the `safe_coordination` function from the main skill's Docker setup.

   ```bash
   safe_coordination cow-order --chain <id> --safe <safe> --sell <token> --buy <token> --amount <raw> [--slippage-bps 100] [--valid-hours 72]
   ```

   - It quotes, posts the order to CoW's API (`signingScheme: presign`) and checks that CoW's UID matches the locally computed one.
   - **`--valid-hours`:** the time owners need to sign and execute, plus a margin. An order that expires before execution can't settle; the Safe only loses gas.
   - The order is public but harmless until the Safe pre-signs it.
4. **Bundle:** put the two `calls` from the output, in order, into `transactions`: `approve(vaultRelayer, amount)` on the sell token, then `setPreSignature(uid, true)` on GPv2Settlement. Wrapping calls go before them.
5. **Propose and simulate** as in the main skill. The bundle is a MultiSend (delegatecall to MultiSendCallOnly).

## PR description

The overview in the template becomes the swap:

| | |
| --- | --- |
| **Leaves the Safe** | `sell` from the output, with the token address |
| **Received, at least** | `minBuy`, with the token address |
| Quote | `quote`, and the slippage in bps |
| Valid until | `validTo` (ISO); after that the order can't settle |
| Order | the `explorerUrl` link, and the full UID |

Under **Checks**, add: "`cow-order`: CoW's UID matches the local UID."

## Replacing or abandoning an order

- **Never pre-signed orders just expire.** Don't cancel them; there's nothing on chain to undo.
- **Replacing** (new amount, slippage or deadline): create a new order, replace the proposal with a new commit, and list the old UID under **Notes** as superseded.
- **After execution,** the approval is used up by the settlement. If the order expires unfilled, the allowance stays; mention that in **Notes**.
