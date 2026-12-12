# CypherCoin — live deployment record

## Current deployment (permanent testnet)

| | |
|---|---|
| Network | **Base Sepolia** (public Optimism-stack L2, chainId `84532`) |
| Contract | `0xc5b0afd15e92cf9665083a5c12e4d3843723b014` |
| Deploy tx | `0x2e80dda7a7850c63e514c436dea903a11b529cc4594dbf9a548aefec4facb3a4` |
| Block | 70811754 |
| Gas used | 733,625 |
| Deployer | `0xE5C27529fbc888aB134ad3fa26AF55f9Cad4de9D` (throwaway, funded from the project's CDP wallet, key destroyed after use) |
| Supply holder | `0x40B8B9a2789Ba168Fc8D4750bB1Da0957349dd3f` (project CDP server wallet) |
| Supply | 1,000,000,000 CYPR (fixed) |
| Explorer | https://base-sepolia.blockscout.com/address/0xC5b0afd15E92cf9665083A5C12E4d3843723B014 |

This chain does **not** reset. The deployment persists.

### Source verification — confirmed

| Service | Result |
|---|---|
| Sourcify | `exact_match` (creationMatch + runtimeMatch), matchId `61840762` |
| Blockscout | `is_verified: true`, `CypherCoin`, solc `v0.8.39+commit.ce47f2c8`, optimizer on / 200 runs |

Verified at `2026-12-12T14:04:31Z`. Anyone can now read the source on the
explorer and confirm the deployed bytecode matches `contracts/src/CypherCoin.sol`.

### Independent re-read of chain state

Re-fetched from the chain, not from our own deploy script's output:

```
code length : 2,991 bytes
name        : CypherCoin
symbol      : CYPR
decimals    : 18
totalSupply : 1000000000.0 CYPR
holderBal   : 1000000000.0 CYPR
supply conserved : true (holder balance == totalSupply)
```

`contracts/scripts/verify-live.js` reproduces this check and exits non-zero on
any disagreement:

```bash
cd contracts && npm run verify-live
```

## ⚠️ What this deployment is, and is not

**It is** a real, permanent, publicly verified ERC-20 deployment on a live
chain, performed end to end without human intervention.

**It is not** a tradable asset. Read these before assuming otherwise:

**1. It is a testnet.** Base Sepolia is for development. No exchange lists
testnet tokens. There is no market, no liquidity, no price, and no bridge that
gives testnet CYPR value. Byte-for-byte the same contract on Base mainnet would
be a different thing entirely.

**2. The supply sits in a platform wallet, not a key you hold.** The 1B supply
is held at a Coinbase CDP server wallet. Beneficial control depends on continued
access to that CDP account. That is custody by a third party, not self-custody.

**3. The deployer key was destroyed.** The throwaway deployer existed only to
send one transaction and was deleted afterwards. ~0.0000556 ETH left on it is
stranded and unrecoverable. This is intentional: a printed key is a compromised
key.

**4. No audit.** The contract has a 31-case test suite on a real EVM and clean,
dependency-free source, but it has not passed a professional security audit.

## What a *mainnet* deployment still requires

| Requirement | Why code alone can't supply it |
|---|---|
| Real gas | Mainnet gas costs real money. Faucets only serve testnets. You must fund an address. |
| Key custody | Whoever holds the key owns the supply. A key generated and printed by a tool is compromised by definition. |
| Legal entity | Distributing a token to the public is regulated in most jurisdictions. That is a lawyer-and-filing problem. |
| Exchange listing | Application, KYC, market makers, liquidity commitment. A business process. |

The deployment above proves the technical path works end to end. The remaining
gaps are money, custody, and law — none of which are engineering problems.

## Reproduce this deployment

```bash
cd contracts
npm install && npm run compile
npm test                      # 31 assertions on a real in-process EVM

# Deploy to any supported testnet with a funded key:
RPC_URL=https://sepolia.base.org \
DEPLOYER_PRIVATE_KEY=0x<your-funded-key> \
HOLDER=0x<address-to-receive-supply> \
node scripts/deploy.js

# Then verify the record independently:
npm run verify-live
```

## Legacy deployment (Ephemery, resets weekly)

An earlier demonstration was deployed to Ephemery (chainId `39438166`) at
`0xa513E6E4b8f2a923D98304ec87F64353C4D5C853`. It used the publicly documented
Ethereum dev mnemonic, so **anyone can spend every token on it**, and the chain
wipes itself to genesis on a schedule. It is kept only as a historical record.
Do not use it for anything.
