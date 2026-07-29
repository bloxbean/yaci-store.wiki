# Blockfrost API Performance Baselines

This page records end-to-end response-time baselines for the Yaci Store Blockfrost-compatible API on a mainnet database. It is intended to make regressions reproducible and to distinguish normal HTTP/database latency from queries whose cost grows poorly with mainnet data volume.

The live OpenAPI document exposes nine tags whose names begin with `Blockfrost`: 73 operations in total. This baseline covers all 72 non-mutating operations. `POST /tx/submit` is the only operation intentionally excluded.

> Last refreshed: **2026-07-29**

## Environment

| Item | Value |
|---|---|
| Yaci Store | `3.0.0-beta3` deployment |
| Network | Cardano mainnet |
| PostgreSQL | 18 |
| Chain position during refresh | Block `13739665`, epoch `646` |
| Core table cardinalities | `address_utxo`: 352.7M, `tx_input`: 341.5M, `assets`: 19.0M rows |
| Additional table cardinalities | `transaction_metadata`: 137.1M, `transaction_scripts`: 58.9M, `datum`: 37.2M, `script`: 156.5K rows |
| Reference external round trip | `GET /api/v1/network`: **0.591 s median** |

The reference round trip is contextual only; it is not subtracted from endpoint timings.

## Method

- Timings are measured from an external client with `curl`, through HTTPS, Nginx, the application, and PostgreSQL.
- Healthy endpoints use the median of three sequential requests.
- Paginated routes use `count=100&page=1`; `order=asc` is included where supported.
- Known expensive endpoints are screened with a 15- or 30-second client timeout, as noted, to avoid repeatedly loading the database.
- `>15 s` or `>30 s` means no response byte was received before the client timeout. It does not mean PostgreSQL stopped executing.
- These are production-style baselines, not isolated database microbenchmarks.
- The transaction-evaluation POST routes are non-mutating and are benchmarked. Transaction submission is not.

## Representative identifiers

- Block: `13732068`
  - Hash: `d4a3b855271401e8df8a60856487f0800c4bed5be9ef54003a8280d1d1399c1e`
  - Slot: `193596362`
  - Epoch/epoch slot: `645/319562`
  - Transactions: 57
- Epoch: `643`
- Pool used for epoch block filtering: `pool1wm5pnu72efdcvjm34r7ykkxx2h549swddjrn6r2aqy3tvjc4l57`
- Transaction:

  ```text
  0d1d90d5a5e7a694a7d126932afbd6cddd824ef389bf068f7f0dc376edff58f9
  ```

- High-activity asset (`hvMIN`, 998,795 mint/burn rows):

  ```text
  d195ca7db29f0f13a00cac7fca70426ff60bad4e1e87d3757fae848468764d494e
  ```

- One-event asset control:

  ```text
  f0ff48bbb7bbe9d59a40f1ce90e9e9d0ff5002ec48f232b49ca0fb9a000643b07363616c70406d61746f
  ```

- Active stake account:

  ```text
  stake1u9p3xle9j24ruy7kyy9kq26wdajtfglcj639u9ryvencjyq2v32pn
  ```

- Address with 204 historical outputs:

  ```text
  addr1q800cnw240qrnsks55pt3e6k27pr8yk9xs94xkaq48zrn0jrzdljty428cfavggtvq45ummykj3l394ztc2xgen83ygq0hqdrh
  ```

- Address with an unspent NIGHT asset:

  ```text
  addr1qyedwlpyxfccl0awszw0cun60ug3sq7z79a53rs3cfxf4p2rzdljty428cfavggtvq45ummykj3l394ztc2xgen83ygq6dvfzl
  ```

  ```text
  0691b2fecca1ac4f53cb6dfb00b7013e561d1f34403b957cbb5af1fa4e49474854
  ```

- Metadata control label: `1234` (7 rows, all with CBOR)
- Plutus V2 script with approximately 448K redeemer rows:

  ```text
  b15a1a010843e8afb6f963b03d452be815b533dad0cd23d819c2d201
  ```

- Native script:

  ```text
  70496277af852c946658c7bd5be433b6d000c2d8d7dd734cc2983f9c
  ```

- Datum:

  ```text
  89bfc28366a02bd4525ba190bb74295b32c6197ba3040ac58f366aa75f48903e
  ```

- Confirmed Plutus transaction used for non-mutating evaluation:

  ```text
  1234c388a6492fed8f73037c0faa2614b8da544596cf42d43209d53c4d80f85e
  ```

## Summary

| Group | Current result |
|---|---|
| Accounts | Healthy on a non-empty active account; medians are 0.505–1.031 s |
| Addresses | Healthy on historical and current multi-asset addresses; medians are 0.516–1.006 s |
| Assets | Low-volume assets are healthy, but global and high-activity asset/policy queries range from about 5 s to multi-minute database work |
| Blocks | Healthy after the additional latest-block and numeric block indexes; successful medians are 0.487–0.820 s |
| Epochs | Healthy except `/epochs/{number}/previous`, which scales with `count` and reaches 24.625 s at 100 epochs |
| Metadata | Slow: global labels takes 7.845 s; JSON and CBOR lookup by a seven-row label both exceed 15 s |
| Scripts | Healthy with successful non-empty responses; medians are 0.505–0.690 s |
| Transactions | All tested GET lookups are approximately 0.486–0.514 s after adding the leading `spent_tx_hash` index |
| Utilities | All three operations succeed; medians are 0.500–0.512 s |

## Blockfrost Blocks

All current values below are three-request medians.

| Endpoint | HTTP | Median |
|---|---:|---:|
| `GET /blocks/{hash_or_number}` | 200 | 0.487 s |
| `GET /blocks/{hash_or_number}/txs` | 200 | 0.495 s |
| `GET /blocks/{hash_or_number}/txs/cbor` | 404 | 0.484 s |
| `GET /blocks/{hash_or_number}/previous` | 200 | 0.820 s |
| `GET /blocks/{hash_or_number}/next` | 200 | 0.812 s |
| `GET /blocks/{hash_or_number}/addresses` | 200 | 0.720 s |
| `GET /blocks/slot/{slot_number}` | 200 | 0.489 s |
| `GET /blocks/latest` | 200 | 0.486 s |
| `GET /blocks/latest/txs` | 200 | 0.491 s |
| `GET /blocks/latest/txs/cbor` | 404 | 0.486 s |
| `GET /blocks/epoch/{epoch_number}/slot/{slot_number}` | 200 | 0.500 s |

The CBOR routes return 404 because transaction CBOR storage is disabled on this deployment. Their timings do not represent successful CBOR retrieval.

### Blocks regressions and current workarounds

| Endpoint | Before | Current | Change |
|---|---:|---:|---|
| `GET /blocks/latest` | 8.5–8.9 s | 0.486 s | Added `idx_block_number_desc_nulls_last` |
| `GET /blocks/{hash_or_number}/addresses` | >45 s for the 57-transaction sample block | 0.720 s | Added `idx_address_utxo_block_number` |

The preferred application fixes are tracked in:

- [#1041: `/blocks/latest` performs a full table scan](https://github.com/bloxbean/yaci-store/issues/1041)
- [#1044: block addresses scans `address_utxo`](https://github.com/bloxbean/yaci-store/issues/1044)

## Blockfrost Epochs

All current values below are three-request medians, except the explicitly noted `/previous` count-scaling measurements.

| Endpoint | HTTP | Median |
|---|---:|---:|
| `GET /epochs/{number}` | 200 | 0.589 s |
| `GET /epochs/{number}/stakes` | 200 | 0.644 s |
| `GET /epochs/{number}/stakes/{pool_id}` | 200 | 0.487 s |
| `GET /epochs/{number}/previous` | 200 | **24.625 s at `count=100`** |
| `GET /epochs/{number}/parameters` | 200 | 0.788 s |
| `GET /epochs/{number}/next` | 200 | 0.839 s |
| `GET /epochs/{number}/blocks` | 200 | 0.500 s |
| `GET /epochs/{number}/blocks/{pool_id}` | 200 | 0.516 s |
| `GET /epochs/latest` | 200 | 0.604 s |
| `GET /epochs/latest/parameters` | 200 | 0.867 s |

The `/next` sample starts from epoch 643 and returns only the available later epochs through the current epoch.

### Previous-epochs scaling

`GET /epochs/643/previous?page=1`

| Count | Response time |
|---:|---:|
| 1 | 0.973 s |
| 10 | 2.773 s |
| 25 | 5.125 s |
| 50 | 9.479 s |
| 100 | 24.625 s |

Each returned epoch calculates `active_stake` by summing its `epoch_stake` snapshot partition. Partition pruning works, but a mainnet snapshot contains about 1.35 million rows. Reducing `count` is the short-term workaround; persisting one precomputed active-stake total per epoch is the recommended application/schema fix.

See [Additional BF Indexes](Additional-BF-Indexes) for the query analysis.

## Blockfrost Transactions

All values below are three-request medians using the representative transaction hash.

| Endpoint | HTTP | Median | Sample response |
|---|---:|---:|---|
| `GET /txs/{hash}` | 200 | 0.506 s | Object |
| `GET /txs/{hash}/withdrawals` | 200 | 0.492 s | Empty array |
| `GET /txs/{hash}/utxos` | 200 | 0.501 s | Object |
| `GET /txs/{hash}/stakes` | 200 | 0.514 s | Empty array |
| `GET /txs/{hash}/required_signers` | 200 | 0.508 s | Empty array |
| `GET /txs/{hash}/redeemers` | 200 | 0.506 s | 1 item |
| `GET /txs/{hash}/pool_updates` | 200 | 0.486 s | Empty array |
| `GET /txs/{hash}/pool_retires` | 200 | 0.499 s | Empty array |
| `GET /txs/{hash}/mirs` | 200 | 0.495 s | Empty array |
| `GET /txs/{hash}/metadata` | 200 | 0.502 s | 1 item |
| `GET /txs/{hash}/metadata/cbor` | 200 | 0.497 s | 1 item |
| `GET /txs/{hash}/delegations` | 200 | 0.499 s | Empty array |
| `GET /txs/{hash}/cbor` | 404 | 0.500 s | CBOR storage disabled |

The empty-array timings validate indexed lookup overhead but are not high-cardinality stress tests.

`POST /tx/submit` was not tested because it is a mutating operation.

The main transaction lookup was previously slow because `tx_input.spent_tx_hash` lacked a leading index. The current baseline includes:

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_tx_input_spent_tx_hash
    ON tx_input (spent_tx_hash);
```

See [Additional BF Indexes](Additional-BF-Indexes) for details.

## Blockfrost Assets

The high-volume column uses `hvMIN`. It has 998,795 mint/burn rows and a current net quantity of 4,474,078. The control column uses a one-event, one-transaction asset with one current holder.

| Endpoint | High-volume input | One-event control | Assessment |
|---|---:|---:|---|
| `GET /assets` | **>30 s**, no first byte | Not applicable | Global query is slow |
| `GET /assets/{asset}` | **5.010 s median** | 0.513 s median | Scales with asset event count |
| `GET /assets/{asset}/txs` | **>30 s**, no first byte | 0.510 s median | Severe on active assets |
| `GET /assets/{asset}/transactions` | **>30 s**, no first byte | 0.512 s median | Severe on active assets |
| `GET /assets/{asset}/history` | **5.389 s median** | 0.512 s median | Scales with asset event count |
| `GET /assets/{asset}/addresses` | **>30 s**, no first byte | 0.540 s median | Severe on widely used assets |
| `GET /assets/policy/{policy_id}` | **26.551 s** | 0.515 s median | Scales with policy volume |

The high-volume policy was:

```text
d195ca7db29f0f13a00cac7fca70426ff60bad4e1e87d3757fae8484
```

The one-record policy control was:

```text
00000002df633853f6a47465c9496721d2d5b1291b8398016c0e87ae
```

### PostgreSQL work after HTTP timeout

The 30-second client timeout did not cancel the matching PostgreSQL queries. They were still active when observed at:

| Query | Still active after |
|---|---:|
| Asset transaction hashes (`/txs`) | 249.6 s |
| Asset transaction details (`/transactions`) | 200.9 s |
| Asset holder aggregation (`/addresses`) | 74.4 s |

All matching queries eventually drained, and the database had no remaining audit queries at the end.

The expected Blockfrost indexes were present, including the asset unit/policy/slot indexes and the GIN index on `address_utxo.amounts`. The preliminary pattern is aggregation, ranking, or grouping over all matching rows before pagination:

- The global asset list builds first-mint information across the full assets relation.
- Asset detail aggregation is repeated by the specialized asset endpoints.
- Asset transaction routes discover and group all matching `address_utxo` transaction hashes before applying the page limit.
- Holder and policy routes aggregate/rank their full candidate sets before pagination.

## Blockfrost Accounts

The representative account has 395 reward rows, 404 stake-history rows, 12 delegations, 9 registrations, 92 withdrawals, 1 MIR, 35 historical payment addresses, 249 outputs, and current multi-asset UTxOs.

All values below are three-request medians.

| Endpoint | HTTP | Median | Sample response |
|---|---:|---:|---|
| `GET /accounts/{stake_address}` | 200 | 0.576 s | Object |
| `GET /accounts/{stake_address}/addresses` | 200 | 0.505 s | 35 items |
| `GET /accounts/{stake_address}/addresses/assets` | 200 | 0.517 s | 1 item |
| `GET /accounts/{stake_address}/addresses/total` | 200 | 0.512 s | Object, 236 transactions |
| `GET /accounts/{stake_address}/delegations` | 200 | 0.643 s | 12 items |
| `GET /accounts/{stake_address}/history` | 200 | 0.676 s | 100 items |
| `GET /accounts/{stake_address}/mirs` | 200 | 0.510 s | 1 item |
| `GET /accounts/{stake_address}/registrations` | 200 | 0.512 s | 9 items |
| `GET /accounts/{stake_address}/rewards` | 200 | 0.704 s | 100 items |
| `GET /accounts/{stake_address}/transactions` | 200 | 1.031 s | 100 items |
| `GET /accounts/{stake_address}/utxos` | 200 | 0.527 s | 3 items |
| `GET /accounts/{stake_address}/withdrawals` | 200 | 0.683 s | 92 items |

The transaction request did not use optional `from` or `to` block filters.

## Blockfrost Addresses

The information, extended, total, and transaction routes use the 204-output historical address. The UTxO routes use the address with one current NIGHT-token UTxO, ensuring that the asset filter returns a non-empty result.

All values below are three-request medians.

| Endpoint | HTTP | Median | Sample response |
|---|---:|---:|---|
| `GET /addresses/{address}` | 200 | 0.520 s | Object |
| `GET /addresses/{address}/extended` | 200 | 0.516 s | Object |
| `GET /addresses/{address}/total` | 200 | 0.622 s | Object |
| `GET /addresses/{address}/transactions` | 200 | 0.642 s | 100 items |
| `GET /addresses/{address}/utxos` | 200 | 0.520 s | 1 item |
| `GET /addresses/{address}/utxos/{asset}` | 200 | 1.006 s | 1 item |

## Blockfrost Metadata

`transaction_metadata` contains approximately 137.1 million rows and occupies about 62 GB including indexes.

| Endpoint | Result | Timing | Sample response |
|---|---|---:|---|
| `GET /metadata/txs/labels` | HTTP 200 | **7.845 s** | 100 labels |
| `GET /metadata/txs/labels/{label}` | Client timeout | **>15 s**, no first byte | Label `1234`, only 7 rows |
| `GET /metadata/txs/labels/{label}/cbor` | Client timeout | **>15 s**, no first byte | Label `1234`, only 7 rows |

The global label timing is a single successful screen and was not repeated because of its database cost.

The JSON and CBOR label endpoints use the same storage lookup. Both were directly screened with the seven-row control label, so their timeouts are not caused by a high-cardinality label. After the JSON clients disconnected, matching parallel PostgreSQL work was still active at 235 seconds. Those abandoned audit backends were cancelled before continuing.

This section records the baseline only; query and index fixes should be analyzed separately.

## Blockfrost Scripts

The JSON endpoint uses a native script. The CBOR and redeemer endpoints use the Plutus V2 script, and both datum routes use the existing datum hash.

All values below are three-request medians.

| Endpoint | HTTP | Median | Sample response |
|---|---:|---:|---|
| `GET /scripts` | 200 | 0.536 s | 100 items |
| `GET /scripts/datum/{datum_hash}` | 200 | 0.507 s | Object |
| `GET /scripts/datum/{datum_hash}/cbor` | 200 | 0.509 s | Object |
| `GET /scripts/{script_hash}` | 200 | 0.511 s | Object |
| `GET /scripts/{script_hash}/cbor` | 200 | 0.509 s | Object |
| `GET /scripts/{script_hash}/json` | 200 | 0.505 s | Object |
| `GET /scripts/{script_hash}/redeemers` | 200 | 0.690 s | 100 items |

## Blockfrost Utilities

The derivation endpoint uses a fixed public xpub test vector with role 0 and index 0. The two evaluation endpoints use the same 6,916-byte confirmed transaction CBOR. The additional-UTxO request uses an empty additional set. Evaluation returned execution units for one spend and one mint redeemer.

All values below are three-request medians.

| Endpoint | HTTP | Median | Sample response |
|---|---:|---:|---|
| `GET /utils/addresses/xpub/{xpub}/{role}/{index}` | 200 | 0.500 s | Derived mainnet address |
| `POST /utils/txs/evaluate?version=5` | 200 | 0.509 s | Successful evaluation |
| `POST /utils/txs/evaluate/utxos?version=5` | 200 | 0.512 s | Successful evaluation |

These POST routes evaluate locally through the configured evaluator and do not submit the transaction.

## Recording future baselines

When adding another Blockfrost group or retesting after a fix, record:

1. Date, Yaci Store version, network, database engine/version, and approximate table cardinality.
2. Exact representative identifiers and whether the response is non-empty.
3. Pagination and ordering parameters.
4. Three-request medians for healthy routes.
5. A single capped 15- or 30-second screen for known expensive routes.
6. HTTP status separately from latency, especially when optional storage such as CBOR is disabled.
7. Before/after timings and a link to the related issue or index guidance.
