1. Fix for **'/api/v1/blockfrost/txs/0d1d90d5a5e7a694a7d126932afbd6cddd824ef389bf068f7f0dc376edff58f9'**
```
  CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_tx_input_spent_tx_hash
      ON tx_input (spent_tx_hash);

  ANALYZE tx_input (spent_tx_hash);
```