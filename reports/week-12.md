# CKBuilder Weekly Report — Week 12

**Author:** Tuan Ngo<br>
**Reporting date:** 3 December 2026<br>
**Status:** live V2 verification<br>
**Project:** [CKB Upgrade Watch](https://github.com/vantuann205/ckb-upgradew_v1)

## Project Scope

This week I verified CKB Upgrade Watch V2 against live mainnet and testnet
indexer data on the deployed site
[ckbupgrade.up.railway.app](https://ckbupgrade.up.railway.app/). No product
code was changed. The work is a holder-facing inspection check, not a wallet
plugin, token-balance tool, or safety audit.

## What I checked

JoyID's published mainnet type-hash Script
(`code_hash` `0xd00c84f0ec8fd441c38bc3f87a371f547190f2fcff88e642bc5bf54b9e318323`,
`hash_type` `type`, `args` `0x`) resolves a live code cell on Mainnet. The
Summary shows network, code-cell outpoint, cell lock, and lock assessment
**custom or unclassified**. History lists five verified versions; versions
2–5 are marked code changed.

![JoyID type-hash Summary on Mainnet](../evidence/week-12/03-joyid-type-summary-mainnet.png)

![JoyID type-hash History on Mainnet](../evidence/week-12/04-joyid-type-history-mainnet.png)

The data1 sample (`code_hash` `0x2222…2222`, `hash_type` `data1`, `args` `0x`)
is reported as a **fixed** code reference. The UI does not invent a replacement
history.

![data1 fixed code reference on Mainnet](../evidence/week-12/05-data1-fixed-reference-mainnet.png)

A public Mainnet address scan returned **1** live cell, about 17,595 CKB,
indexer block `0x1432988`, no Type Scripts, and no 500-cell cap.

![Mainnet address scan](../evidence/week-12/06a-address-scan-mainnet.png)

A public Testnet address scan returned **11** live cells, about 10,280 CKB,
indexer block `0x1632cf6`, six Type Scripts, and no 500-cell cap.

![Testnet address scan](../evidence/week-12/06b-address-scan-testnet.png)

Addresses used:

```text
mainnet  ckb1qzda0cr08m85hc8jlnfp3zer7xulejywt49kt2rr0vthywaa50xwsq0llmdvhuu7a6lk29wtqcl8hgfhj584wlca79thc
testnet  ckt1qzda0cr08m85hc8jlnfp3zer7xulejywt49kt2rr0vthywaa50xwsq0lllvtnp0lsruvf50nl8rtqy4p0r8pzjqm24ry7
```

## Wallet / CCC notes

These notes follow the JoyID live result; they are product direction, not a
plugin.

- A wallet should inspect Type Scripts on cells in a transaction before
  signing or sending, not only lock and capacity.
- Label a Script **standard** only when a live Type ID code cell is found and
  the code-cell lock matches a recognized pattern.
- This JoyID code-cell lock is **custom or unclassified**, so the UI must not
  call it standard.
- Report **not enough data** when history is partial or capped, no live code
  cell is found, or lock classification is unknown. Standard is not a safety
  verdict.

## What was not captured

The operator set did not include local `npm test` / `npm run build` /
`npx tsc --noEmit`, the `/api/health` JSON pages, or a CKB Explorer tab next
to a History transaction. Those items are not claimed as verified here.

See the [Week 12 evidence index](../evidence/week-12/README.md).
