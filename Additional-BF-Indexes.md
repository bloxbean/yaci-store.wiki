1. 
```
  CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_tx_input_spent_tx_hash
      ON tx_input (spent_tx_hash);

  ANALYZE tx_input (spent_tx_hash);
```