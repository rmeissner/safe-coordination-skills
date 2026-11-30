# Bundle: native and ERC-20 transfers

Use for sending the native token or an ERC-20 from the Safe to a recipient.

## Checks before building

- **Recipient:** checksummed, not the Safe itself, and not the token contract. If the user gave a name or ENS, resolve it and show the address to the user before proposing.
- **Contract recipients:** check `eth_getCode`. A contract can receive tokens it can't move; say so in **Notes** when the recipient is a contract.
- **Amount:** convert with the token's `decimals` (from `safe-info`), and check the Safe holds at least that amount. "All" means the `raw` balance.

## Calls

Use the `safe_coordination` function from the main skill's Docker setup.

- **ERC-20:**

  ```bash
  safe_coordination encode-call --to <token> --sig "transfer(address,uint256)" -- <recipient> <raw amount>
  ```

- **Native token:** no encoding; the transaction is `{ "to": "<recipient>", "value": "<wei>", "data": "0x" }`.
- **Several transfers** go in one bundle, one transaction each; the proposal becomes a MultiSend.

## PR description

| | |
| --- | --- |
| **Leaves the Safe** | the amount, the token and its address (or "native") |
| **Recipient** | the address, and the name the user gave for it |

Add one row per transfer for a batch.
