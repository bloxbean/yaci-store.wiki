For end-to-end timings across the Blocks, Epochs, Transactions, and Assets groups, see [Blockfrost API Performance Baselines](Blockfrost-API-Performance-Baselines).

1. Slow **'/api/v1/blockfrost/txs/0d1d90d5a5e7a694a7d126932afbd6cddd824ef389bf068f7f0dc376edff58f9'**

Reason: The root cause is a missing leading index on tx_input.spent_tx_hash.

```
  CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_tx_input_spent_tx_hash
      ON tx_input (spent_tx_hash);

  ANALYZE tx_input (spent_tx_hash);
```

2.  (Need to verify) address_utxo.tx_hash also lacks a leading index, but its lookup took only ~220 ms. An index on address_utxo(tx_hash) can be added later.

3. Slow **`GET /api/v1/blockfrost/epochs/{number}/previous`**

Example:

```
GET /api/v1/blockfrost/epochs/643/previous?count=100&page=1
```

Observed mainnet response times:

| Count | Response time |
|---:|---:|
| 1 | 0.973 s |
| 10 | 2.773 s |
| 25 | 5.125 s |
| 50 | 9.479 s |
| 100 | 24.625 s |

Reason: Each returned epoch includes `active_stake`. The current query maps each active epoch to its `epoch_stake` snapshot partition and calculates `SUM(amount)` for every requested epoch. Partition pruning works, but PostgreSQL still needs to read and aggregate every stake row in each selected partition. A single mainnet partition contains about 1.35 million rows; a direct aggregate over one cached partition took about 103 ms.

**Index guidance:** No simple additional index is recommended for this endpoint. The query already filters on the `epoch` partition key, and an index cannot avoid reading all `amount` values required by `SUM(amount)`.

Short-term workaround: request smaller pages by reducing `count`.

Recommended application/schema fix: persist one precomputed total-active-stake value per epoch when the stake snapshot is created, or maintain an equivalent summary/materialized table. The previous-epochs query can then fetch at most 100 summary rows instead of aggregating up to 100 full stake partitions.
