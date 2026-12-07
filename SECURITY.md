# Security Policy

## Reporting a vulnerability

Open a private security advisory on this repository, or email the maintainers.
Do not open a public issue for a vulnerability.

## Scope

In scope: `contracts/src/CypherCoin.sol` and the deployment scripts.

## What has been done

- 31 automated tests against a real EVM (Ganache) covering metadata, transfers,
  allowance accounting, infinite-allowance semantics, every revert path, burn
  accounting, EIP-2612 permit (success, replay, expiry, wrong signer), and the
  global invariant `sum(balances) + burned == totalSupply`.
- No external calls, no delegatecall, no assembly, no proxy, no upgrade path.
- No owner or admin role exists, so there is no privileged key to compromise.

## What has NOT been done

- **No independent audit.** Automated tests are not an audit.
- No formal verification.
- No bug bounty.
- No economic review.

Do not deploy this contract with value you cannot afford to lose until an
independent audit has been completed.

## Known limitation: not post-quantum

Transfers are authorised by secp256k1 ECDSA. A cryptographically relevant
quantum computer could forge signatures. This is documented in the README; it
is an accepted tradeoff for EVM/exchange compatibility, not an oversight.
