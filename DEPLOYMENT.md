# CypherCoin — live deployment record

## Current deployment

| | |
|---|---|
| Network | **Ephemery** (public Ethereum testnet, chainId `39438166`) |
| Contract | `0xa513E6E4b8f2a923D98304ec87F64353C4D5C853` |
| Deploy tx | `0xa34171cb35a40106f77480c10e86abcb7b050b3b5b22a59c1af0fb7fd5a6b080` |
| Block | 117023 |
| Gas used | 4,954,739 |
| Supply | 1,000,000,000 CYPR (fixed) |
| Explorer | https://explorer.ephemery.dev/address/0xa513E6E4b8f2a923D98304ec87F64353C4D5C853 |

Independently verified by re-reading the chain (not the deploy script's own output):

```
code length : 2,991 bytes
name        : CypherCoin
symbol      : CYPR
decimals    : 18
totalSupply : 1000000000.0 CYPR
tx status   : SUCCESS
```

## Live transfer proof

The token was exercised on the real chain, not just read:

| | |
|---|---|
| Tx | `0x91e61a1de7f7bd7df389801cfeb0b21441bcfb2080a29dc996eb8e65f00eb4c3` |
| Block | 117025 |
| Gas used | 140,651 |
| Status | SUCCESS |
| Amount | 250,000 CYPR |
| Recipient | `0x70997970C51812dc3A010C7d01b50e0d17dc79C8` |
| Supply conserved | **YES** (sum of balances == totalSupply) |

## ⚠️ Read this before treating the deployment as yours

**1. Ephemery resets weekly.** The chain wipes itself to genesis on a schedule.
This contract and every balance on it will disappear. The address above is a
demonstration, not a permanent asset.

**2. The deployer key is public.** The deployment used the documented Ethereum
dev mnemonic (`test test test ... junk`) because that is the only key that is
pre-funded on Ephemery without human intervention. **Anyone in the world knows
that private key.** Every CYPR on this deployment is spendable by anyone. It has
no value and must never be sent anything of value.

**3. It is a testnet.** No exchange lists testnet tokens. There is no market, no
liquidity, and no price.

**4. Source is unverified on the explorer.** The Ephemery explorer does not
expose a Standard-JSON verification API from this environment.

## What a permanent deployment requires

| Requirement | Why it can't be automated |
|---|---|
| Funded wallet | Real gas costs real money. No faucet gives mainnet ETH. |
| Private key custody | Someone must hold a key only they control. A key I generate and print is compromised. |
| Source verification | Needs an explorer API key tied to an account you own. |
| Exchange listing | Application, legal entity, KYC, market makers, liquidity. Business process, not code. |

## Reproduce this deployment

```bash
cd contracts
npm install && npm run compile
RPC_URL=https://rpc.ephemery.dev \
DEPLOYER_PRIVATE_KEY=$(node -e "const{ethers}=require('ethers');console.log(ethers.HDNodeWallet.fromPhrase('test test test test test test test test test test test junk').privateKey)") \
node scripts/deploy.js
```
