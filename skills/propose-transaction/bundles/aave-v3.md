# Bundle: Aave v3 supply and withdraw

Use for moving tokens into or out of an Aave v3 position. The Safe holds the aToken; its balance grows with interest.

## Addresses

- **Pool:** read it from the aToken, not from memory: `POOL()` on the aToken.
- **Underlying:** `UNDERLYING_ASSET_ADDRESS()` on the aToken. `supply` and `withdraw` take the underlying, not the aToken.
- **Native token:** Aave lists the wrapped token (WXDAI, WETH). Wrap with `deposit()` first, or unwrap with `withdraw(uint256)` afterwards, as extra calls in the same bundle.

## Supply

Use the `safe_coordination` function from the main skill's Docker setup.

```bash
safe_coordination encode-call --to <underlying> --sig "approve(address,uint256)" -- <pool> <raw amount>
safe_coordination encode-call --to <pool> --sig "supply(address,uint256,address,uint16)" -- <underlying> <raw amount> <safe> 0
```

- Approve exactly the amount, not unlimited.
- `onBehalfOf` is the Safe, and the referral code is `0`.

## Withdraw

```bash
safe_coordination encode-call --to <pool> --sig "withdraw(address,uint256,address)" -- <underlying> <raw amount> <safe>
```

- **Exact amounts:** use the amount the user asked for. Only use `type(uint256).max` (`115792089237316195423570985008687907853269984665640564039457584007913129639935`) when the user asks to withdraw everything; it then includes the interest earned until execution.
- **Recipient:** the Safe, unless the user names another address. Then follow the transfer checks in `erc20-transfer.md`.
- **Health factor:** if the Safe also borrows, a withdraw can fail; `simulate` shows that as a revert.

## Swapping between positions

Don't withdraw, swap and supply. Sell one aToken for the other with a CoW order (`cow-swap.md`).

## PR description

| | |
| --- | --- |
| **Leaves the Safe** | the underlying (supply) or the aToken (withdraw), with the amount |
| **Received** | the aToken or the underlying, 1:1 at execution |
| Pool | the Pool address, read from `POOL()` |

Under **Notes**, mention that the aToken balance grows until execution, so the amounts change slightly.
