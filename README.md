# clone-lin-morpho-healthy

Experimental **LIN** clone of Morpho Blue `_isHealthy` leftover
(uint64-scale 3-arg leftover of `borrowShares == 0` returns true **without**
`IOracle.price`;
4-arg leftover of `toAssetsUp` without VIRTUAL then
`coll.mulDivDown(price, SCALE).wMulDown(lltv)` VIEW `maxb >= borrowed`;
no `HEALTHY_POSITION` invert; no LIF/seize).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [morpho-org/morpho-blue](https://github.com/morpho-org/morpho-blue) `a4e7e59d1260200a3e40ada6de1a4414d151ac25`
  - `src/Morpho.sol` sha256 `bc0f0e49d54ccc94557b20b1a1d962f6b64bb3cd7c57c1e74f76e51a47ffa0f6` blob `ab064b646bf161b1510e2575a99412cdc2a43ebb` (GPL-2.0-or-later)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_morpho_healthy.lin`](src/lin_morpho_healthy.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/morpho_healthy_c11.c`](test/oracles/morpho_healthy_c11.c)
- **Transpitable kernel:** [`test/oracles/morpho_healthy_kernel.c`](test/oracles/morpho_healthy_kernel.c)
- **Proofs (lin-open only):** `examples/morpho_healthy/` and `make morpho-healthy-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/uint128/mapping/Yul/keccak/ecrecover/unchecked/address/onlyOwner/msg.sender/emit/IOracle/VIRTUAL_SHARES. Not a production Morpho Blue health check.

Named goldens (uint64-scale leftover of `_isHealthy`):

| id | leftover of | result |
|---|---|---|
| zero(0) | borrowShares==0 3-arg short-circuit | **1** |
| zero(1) | must convert shares | **0** |
| needs_oracle(0) | 3-arg skip IOracle | **0** |
| needs_oracle(1) | 3-arg would fetch | **1** |
| assets_up(1000,20000,20000) | 1:1 ceil | **1000** |
| assets_up(1,20000,3000) | ceil vs floor=6 | **7** |
| quoted(1000,10000) | 1.0*SCALE | **1000** |
| maxb(1000,10000,8600) | 86% LLTV | **860** |
| maxb(8,10000,8600) | floor 86% of 8 | **6** |
| healthy4 exact 860 | maxb>=borrowed | **1** |
| healthy4 over 861 | one unit over | **0** |
| healthy4 1:1 1000 vs 86% | quoted 1000 < 860 | **0** |
| healthy4 dust ceil7 vs floor6 | protocol rounds against borrower | **0** |
| healthy4 dust on 1000 coll | 7<=860 | **1** |
| healthy3 shares=0 even I64MIN | 3-arg short-circuit | **1** |
| view() | no write/seize | **1** |
| seize() | no LIF unlike liquidate leftover | **0** |
| invert() | no HEALTHY_POSITION invert | **0** |
| anyone_ok() | no onlyOwner | **1** |
| owner_ok() | no onlyOwner | **0** |
| oracle() | IOracle not executed | **0** |

coll, price, lltv, shares, tba and tbs are function arguments
(Solidity uses `position[id][borrower]`, `IOracle(marketParams.oracle).price()`,
`VIRTUAL_SHARES=1e6`, `ORACLE_PRICE_SCALE=1e36`, `keccak256` MarketParams.id).
Distinct from liquidate leftover of LIF/seize invert
(`clone-lin-morpho-liq`)
and withdrawCollateral leftover of remaining coll after sub without share conversion
(`clone-lin-morpho-withdrawcoll`).

## Reproduce proofs (in lin-open)

```
make morpho-healthy-proof
```

## Not claimed

uint256 / uint128 / mapping / Yul / keccak256 / ecrecover / unchecked /
`address` / `onlyOwner` / `msg.sender` / `emit` / `IOracle` / `VIRTUAL_SHARES=1e6` /
`ORACLE_PRICE_SCALE=1e36`.
LIN replacing Morpho or the EVM. TVL or dollar savings. zk soundness.
