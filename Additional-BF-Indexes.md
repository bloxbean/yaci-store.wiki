1. Slow **'/api/v1/blockfrost/txs/0d1d90d5a5e7a694a7d126932afbd6cddd824ef389bf068f7f0dc376edff58f9'**

Reason: The root cause is a missing leading index on tx_input.spent_tx_hash.

```
  CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_tx_input_spent_tx_hash
      ON tx_input (spent_tx_hash);

  ANALYZE tx_input (spent_tx_hash);
```

2.  (Need to verify) address_utxo.tx_hash also lacks a leading index, but its lookup took only ~220 ms. An index on address_utxo(tx_hash) can be added later.