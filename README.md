# CypherCoin (CYPR)

Reference implementation of the **CypherCoin** ERC-20 token: one Solidity file,
no dependencies, no owner keys, fixed supply, fully tested on a real EVM.

This repository is the **public technical reference** for the token contract.
It contains the contract, its tests, and the deployment tooling — nothing from
the private trading system it was built for.

```
contracts/
├── src/CypherCoin.sol      the token (single file, 3.6 kB bytecode)
├── build/CypherCoin.json   compiled artifact (abi + bytecode)
├── scripts/compile.js      solc build
├── scripts/test-local.js   31 real-EVM tests (ganache)
└── scripts/deploy.js       deploy + on-chain verification
```

| | |
|---|---|
| Name | CypherCoin |
| Symbol | CYPR |
| Decimals | 18 |
| Max supply | 1,000,000,000 — fixed, `immutable`, no mint function |
| Standard | ERC-20 + EIP-2612 (`permit`) |
| Solidity | ^0.8.24 |
| Tests | **31 / 31 passing** |

## Live deployment (testnet)

CypherCoin is deployed and functioning on the **Ephemery** public Ethereum
testnet:

| | |
|---|---|
| Contract | `0xa513E6E4b8f2a923D98304ec87F64353C4D5C853` |
| Network | Ephemery, chainId `39438166` |
| Deploy tx | `0xa34171cb35a40106f77480c10e86abcb7b050b3b5b22a59c1af0fb7fd5a6b080` |
| Transfer tx | `0x91e61a1de7f7bd7df389801cfeb0b21441bcfb2080a29dc996eb8e65f00eb4c3` |

Verified by reading the chain back: `name=CypherCoin`, `symbol=CYPR`,
`decimals=18`, `totalSupply=1e9`, and a real 250,000 CYPR transfer landed with
supply conserved.

**Read [`DEPLOYMENT.md`](DEPLOYMENT.md) before treating this as an asset.**
Ephemery wipes itself weekly, and the deployer key is a publicly known dev
mnemonic — so every token on it is spendable by anyone and has no value.

## Quick start

```bash
cd contracts
npm install
npm run compile     # -> build/CypherCoin.json
npm test            # deploys to a real EVM, asserts 31 cases
```

```
── results ──
  PASS  name() == CypherCoin
  PASS  symbol() == CYPR
  PASS  totalSupply() == 1e9 * 1e18
  PASS  transfer credits recipient
  PASS  Infinite allowance not decremented
  PASS  approve non-zero -> non-zero reverts (race guard)
  PASS  permit sets allowance from signature
  PASS  permit replay rejected (nonce advanced)
  PASS  permit expired deadline rejected
  PASS  DOMAIN_SEPARATOR matches EIP-712 computation
  PASS  sum(balances) + burned == totalSupply
  ...
31 passed, 0 failed, 31 total
```

## Deploy

```bash
export RPC_URL=https://sepolia.base.org
export DEPLOYER_PRIVATE_KEY=0x...
node scripts/deploy.js
```

The script prints the gas estimate, refuses any unrecognised chain unless
`ALLOW_MAINNET=1`, and re-reads `totalSupply` / `symbol` / `name` /
`balanceOf(holder)` from the chain afterwards to confirm the deployment
actually matches the artifact.

Supported testnets: Sepolia (11155111), Base Sepolia (84532), BSC Testnet (97),
Arbitrum Sepolia (421614), Optimism Sepolia (11155420), Polygon Amoy (80002).

## Security properties

**Present:**
- Fixed supply set once at construction; `totalSupply` is `immutable`
- No owner, admin, pause, blacklist, or upgradability — nobody can freeze funds
- `permit` replay-protected by per-owner nonce; deadline enforced
- Approve-race guard (non-zero → non-zero requires going through zero first)
- Custom errors, no assembly, no external calls, no delegatecall
- `DOMAIN_SEPARATOR` recomputed on chain-id change (hard-fork safe)

**Absent by design:** minting, pausing, blacklisting, transfer fees, rebasing,
proxies, upgrade paths.

## ⚠️ This contract is NOT post-quantum

Transfers and permits are authorised by **secp256k1 ECDSA** — the same scheme as
Ethereum and Bitcoin. A cryptographically relevant quantum computer could forge
an ECDSA key and take any balance.

This is stated plainly because it is a real, unresolved tradeoff:

| Path | Quantum-resistant | Exchange-listable |
|---|---|---|
| EVM ERC-20 (this repo) | ❌ | ✅ in principle |
| Native post-quantum chain (ML-DSA-65) | ✅ | ❌ no exchange lists it |

A token that can be listed on existing exchanges must run on an existing chain,
and existing chains use ECDSA. Choosing listability means deferring quantum
resistance. Anyone who tells you otherwise is selling something.

## What this repo does NOT claim

- **Not audited.** 31 passing tests are not a security audit.
- **Not deployed.** There is no live contract address in this repo; you deploy your own.
- **Not listed anywhere.** A token contract is not a listed asset. Listing requires
  exchange application, liquidity, market makers, legal entity and compliance —
  none of which a smart contract can provide.
- **No investment value.** A token with no exchange listing, no liquidity and no
  legal agreement behind it has no market price and cannot be sold.

## License

MIT
