---
name: blockchain-contract-attack
description: >-
  Blockchain/Smart contract:Etherscan,slither/mythril,Reentrancy/Access Control/Oracle/Flash loan,Cross-chain bridge,RPCExposed.Use when auditing smart contracts, DeFi, or blockchain attack surfaces.
metadata:
  tags: [Penetration testing, penetration-testing, red team]
---

## Blockchain / Smart contract

```
=== Blockchain/Smart contract ===
source code: Etherscan getsourcecode API | audit slither/mythril/manticore
manual: Reentrancy(.call{value}transfer money before changing status violatesC-E-I) | Access Control(onlyOwnerMissing) | Integer overflow(<0.8NoneSafeMath)
  oracle manipulation(Flash loan instant manipulationAMMprice) | Random numbers(block.timestampcontrollable) | Authorization abuse(unlimitedapprove/permitReplay) | delegatecallProxystorageConflict
DeFi: Flash loan attack/Sandwich(Race ahead)/Governance attack/Signature replay | Cross-chain bridge:Signature threshold bypass/Replay | RPC:expose8545Directeth_sendTransaction
```
