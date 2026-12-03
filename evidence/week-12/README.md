# Week 12 Evidence Index

**Evidence date:** 3 December 2026

Live checks of [CKB Upgrade Watch V2](https://ckbupgrade.up.railway.app/).
Screenshots were mapped from the operator capture set; missing checklist items
are listed as not captured.

| Evidence | Activity | Result |
| --- | --- | --- |
| [03-joyid-type-summary-mainnet.png](./03-joyid-type-summary-mainnet.png) | Analyze JoyID type-hash Script on Mainnet | Live code cell found; lock **custom or unclassified**; indexer tip `0x14329fb` |
| [04-joyid-type-history-mainnet.png](./04-joyid-type-history-mainnet.png) | History tab for the same Script | Five verified versions; versions 2–5 marked code changed |
| [05-data1-fixed-reference-mainnet.png](./05-data1-fixed-reference-mainnet.png) | Analyze data1 sample on Mainnet | **Code reference is fixed**; no invented upgrade timeline |
| [06a-address-scan-mainnet.png](./06a-address-scan-mainnet.png) | Scan public Mainnet address | 1 live cell, ~17,595 CKB, block `0x1432988`, 0 Type Scripts |
| [06b-address-scan-testnet.png](./06b-address-scan-testnet.png) | Scan public Testnet address | 11 live cells, ~10,280 CKB, block `0x1632cf6`, 6 Type Scripts |

![JoyID Summary](./03-joyid-type-summary-mainnet.png)

![JoyID History](./04-joyid-type-history-mainnet.png)

![data1 fixed reference](./05-data1-fixed-reference-mainnet.png)

![Mainnet address scan](./06a-address-scan-mainnet.png)

![Testnet address scan](./06b-address-scan-testnet.png)

Not captured: local test/build/typecheck, health endpoint JSON, Explorer
side-by-side with a History transaction.

## Reproduction (site)

```text
https://ckbupgrade.up.railway.app/
Script + Mainnet + JoyID type JSON  -> Analyze script
Script + Mainnet + data1 JSON       -> Analyze script
Address + Mainnet or Testnet        -> Scan address
```
