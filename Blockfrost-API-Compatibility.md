# Detailed Comparison

## Cardano >> Epochs

|Blockfrost API|Description|Current Yaci API|Future Yaci API (prefix = /api/v1/blockfrost)|Compatible|Identified Gaps|
|---|---|---|---|---|---|
|GET /epochs/latest|Latest epoch - Return the information about the latest, therefore current, epoch.|GET /api/v1/epochs/latest|GET /epochs/latest|Yes|None|
|GET /epochs/latest/parameters|Latest epoch protocol parameters - Return the protocol parameters for the latest epoch.|GET /api/v1/epochs/latest/parameters|GET /epochs/latest/parameters|Partially|Fields to add: 1. epoch 2. cost_models_raw<br>Fields to remove: 1. min_utxo 2. dvtpp_security_group<br>Fields to change: 1. dvt_ppnetwork_group → dvt_p_p_network_group 2. dvt_ppeconomic_group → dvt_p_p_economic_group 3. dvt_pptechnical_group → dvt_p_p_technical_group 4. dvt_ppgov_group → dvt_p_p_gov_group|
|GET /epochs/{number}|Specific epoch - Return the content of the requested epoch.|Missing|GET /epochs/{number}|No|Missing API|
|GET /epochs/{number}/next|Listing of next epochs - Return the list of epochs following a specific epoch. Supports pagination.|Missing|GET /epochs/{number}/next|No|Missing API|
|GET /epochs/{number}/previous|Listing of previous epochs - Return the list of epochs preceding a specific epoch. Supports pagination.|Missing|GET /epochs/{number}/previous|No|Missing API|
|GET /epochs/{number}/stakes|Stake distribution - Return the active stake distribution for the specified epoch. Supports pagination.|GET /api/v1/epochs/{epoch}/stake|GET /epochs/{number}/stakes|Partially|Fields to remove: 1. epoch 2. pool_hash 3. delegation_epoch<br>Fields to change: 1. address → stake_address|
|GET /epochs/{number}/stakes/{pool_id}|Stake distribution by pool - Return the active stake distribution for the epoch specified by stake pool. Supports pagination.|GET /api/v1/epochs/{epoch}/stake|GET /epochs/{number}/stakes/{pool_id}|No|Fields to remove: 1. epoch 2. pool_hash 3. delegation_epoch 4. pool_id (make it a path param)<br>Fields to change: 1. address → stake_address<br>Comments: Need a list of address → amount mappings for a pool.|
|GET /epochs/{number}/blocks|Block distribution - Return the blocks minted for the epoch specified. Supports pagination.|GET /api/v1/blocks/epoch/{epoch}|GET /epochs/{number}/blocks|No|Fields to add: 1. Block Hash String<br>Fields to remove: All existing fields<br>Comments: The current API returns details of the block. We just need the hash to comply.|
|GET /epochs/{number}/blocks/{pool_id}|Block distribution by pool - Return the block minted for the epoch specified by stake pool. Supports pagination.|GET /api/v1/blocks/pool/{poolId}|GET /epochs/{number}/blocks/{pool_id}|Partially|Fields to remove: 1. epoch 2. number 3. pool_id<br>Comments: Epoch is currently a query param. Change that to path param to comply|
|GET /epochs/{number}/parameters|Protocol parameters - Return the protocol parameters for the epoch specified.|GET /api/v1/epochs/{number}/parameters|GET /epochs/{number}/parameters|Partially|Fields to add: 1. epoch 2. cost_models_raw<br>Fields to remove: 1. min_utxo 2. pvtpp_security_group<br>Fields to change: 1. dvt_ppnetwork_group → dvt_p_p_network_group 2. dvt_ppeconomic_group → dvt_p_p_economic_group 3. dvt_pptechnical_group → dvt_p_p_technical_group 4. dvt_ppgov_group → dvt_p_p_gov_group|


## Cardano >> Assets

| Blockfrost API                   | Description                                                                                       | Current Yaci API                           | Future Yaci API (prefix = /api/v1/blockfrost) | Compatible | Identified Gaps                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| -------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------ | --------------------------------------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GET /assets                      | Assets list - Return the list of assets with pagination support.                                  | Missing                                    | GET /assets                                   | No         | Missing API                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| GET /assets/{asset}              | Specific asset - Return the details of the requested asset.                                       | GET /api/v1/assets/{asset}                 | GET /assets/{asset}                           | Partially  | Fields to Add  <br>1. asset  <br>2. policy_id  <br>3. unit  <br>4. initial_mint_tx_hash  <br>5. mint_or_burn_count  <br>6. onchain_metadata  <br>7. onchain_metadata_standard  <br>8. onchain_metadata_extra  <br>9. metadata (name, description, ticker, url, logo, decimals)  <br>  <br> Fields to Remove  <br>1. block_number  <br>2. block_time  <br>3. slot  <br>4. tx_hash  <br>5. mint_type  <br>  <br>Fields to Change  <br>1. policy → policy_id  <br>2. quantity (type: number → string)\| |
| GET /assets/{asset}/history      | Asset history - Return the history of the requested asset. Supports pagination.                   | Missing                                    | GET /assets/{asset}/history                   | Partially  | Fields to Add<br><br>Fields to Remove<br>1. block_number<br>2. block_time<br>3. slot<br>4. policy<br>5. asset_name<br>6. unit<br>7. fingerprint<br>8. mint_type<br><br>Fields to Change<br>1. quantity (type: number → string, and rename to "amount")<br>2. mint_type -> action                                                                                                                                                                                                                     |
| GET /assets/{asset}/transactions | Asset transactions - Return the transactions related to the requested asset. Supports pagination. | Missing                                    | GET /assets/{asset}/transactions              | Partially  | Fields to Add<br>1. Transaction Index<br><br>Fields to Remove<br>1. block_number<br><br>Fields to Change<br>                                                                                                                                                                                                                                                                                                                                                                                         |
| GET /assets/{asset}/addresses    | Asset addresses - Return all addresses that hold the requested asset. Supports pagination.        | Missing                                    | GET /assets/{asset}/addresses                 | No         | Missing API                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| GET /assets/policy/{policy_id}   | Assets of a specific policy<br>List of asset minted under a specific policy                       | GET /api/v1/assets/policy/{policy}/history | GET /assets/policy/{policy_id}                | Partially  | Fields to Add<br>1. asset<br><br> Fields to Remove<br>1. block_number<br>2. block_time<br>3. slot<br>4. tx_hash<br>5. policy<br>6. asset_name<br>7. unit<br>8. fingerprint<br>9. mint_type<br><br>## Fields to Change<br>1. quantity (type: number → string)                                                                                                                                                                                                                                         |


## Cardano >> Blocks

|Blockfrost API|Description|Current Yaci API|Future Yaci API (prefix = /api/v1/blockfrost)|Compatible|Identified Gaps|
|---|---|---|---|---|---|
|GET /blocks/latest|Latest block - Return the latest block available to the backends, also known as tip of the blockchain.|Missing|GET /blocks/latest|No|Missing API|
|GET /blocks/latest/txs|Latest block transactions - Return the transactions within the latest block. Supports pagination.|Missing|GET /blocks/latest/txs|No|Missing API|
|GET /blocks/{hash_or_number}|Specific block - Return the content of the requested block.|GET /api/v1/blocks/{hash}|GET /blocks/{hash_or_number}|Partially|Need to support both hash and block number as parameters|
|GET /blocks/{hash_or_number}/next|Next blocks - Return the list of blocks following a specific block. Supports pagination.|Missing|GET /blocks/{hash_or_number}/next|No|Missing API|
|GET /blocks/{hash_or_number}/previous|Previous blocks - Return the list of blocks preceding a specific block. Supports pagination.|Missing|GET /blocks/{hash_or_number}/previous|No|Missing API|
|GET /blocks/{hash_or_number}/txs|Block transactions - Return the transactions within the specified block. Supports pagination.|Missing|GET /blocks/{hash_or_number}/txs|No|Missing API|

## Cardano >> Transactions

|Blockfrost API|Description|Current Yaci API|Future Yaci API (prefix = /api/v1/blockfrost)|Compatible|Identified Gaps|
|---|---|---|---|---|---|
|GET /txs/{hash}|Specific transaction - Return the details of the requested transaction.|GET /api/v1/transactions/{hash}|GET /txs/{hash}|Partially|Need to verify field compatibility|
|GET /txs/{hash}/utxos|Transaction UTXOs - Return the UTXO inputs and outputs of the transaction.|Missing|GET /txs/{hash}/utxos|No|Missing API|
|GET /txs/{hash}/stakes|Transaction stake certificates - Return the stake certificates contained within the transaction if any.|Missing|GET /txs/{hash}/stakes|No|Missing API|
|GET /txs/{hash}/delegations|Transaction delegations - Return the delegation certificates contained within the transaction if any.|Missing|GET /txs/{hash}/delegations|No|Missing API|
|GET /txs/{hash}/withdrawals|Transaction withdrawals - Return the withdrawals contained within the transaction if any.|Missing|GET /txs/{hash}/withdrawals|No|Missing API|
|GET /txs/{hash}/mints|Transaction mints - Return the mint metadata contained within the transaction if any.|Missing|GET /txs/{hash}/mints|No|Missing API|
|GET /txs/{hash}/redeemers|Transaction redeemers - Return the redeemers of the transaction if any.|Missing|GET /txs/{hash}/redeemers|No|Missing API|

## Cardano >> Accounts

|Blockfrost API|Description|Current Yaci API|Future Yaci API (prefix = /api/v1/blockfrost)|Compatible|Identified Gaps|
|---|---|---|---|---|---|
|GET /accounts/{stake_address}|Account information - Return the details of the requested account.|Missing|GET /accounts/{stake_address}|No|Missing API|
|GET /accounts/{stake_address}/addresses|Account addresses - Return all addresses associated with the requested account. Supports pagination.|Missing|GET /accounts/{stake_address}/addresses|No|Missing API|
|GET /accounts/{stake_address}/rewards|Account rewards - Return the rewards history for the requested account. Supports pagination.|Missing|GET /accounts/{stake_address}/rewards|No|Missing API|
|GET /accounts/{stake_address}/history|Account delegation history - Return the delegation history for the requested account. Supports pagination.|Missing|GET /accounts/{stake_address}/history|No|Missing API|
|GET /accounts/{stake_address}/delegations|Account delegations - Return the delegation certificates for the requested account. Supports pagination.|Missing|GET /accounts/{stake_address}/delegations|No|Missing API|
|GET /accounts/{stake_address}/registrations|Account registrations - Return the registration certificates for the requested account. Supports pagination.|Missing|GET /accounts/{stake_address}/registrations|No|Missing API|
|GET /accounts/{stake_address}/withdrawals|Account withdrawals - Return the withdrawal history for the requested account. Supports pagination.|Missing|GET /accounts/{stake_address}/withdrawals|No|Missing API|
|GET /accounts/{stake_address}/mirs|Account MIR certificates - Return the MIR certificates for the requested account. Supports pagination.|Missing|GET /accounts/{stake_address}/mirs|No|Missing API|

## Cardano >> Addresses

|Blockfrost API|Description|Current Yaci API|Future Yaci API (prefix = /api/v1/blockfrost)|Compatible|Identified Gaps|
|---|---|---|---|---|---|
|GET /addresses/{address}|Address information - Return the details of the requested address.|GET /api/v1/addresses/{address}|GET /addresses/{address}|Partially|Need to verify field compatibility|
|GET /addresses/{address}/extended|Address extended information - Return extended details of the requested address.|Missing|GET /addresses/{address}/extended|No|Missing API|
|GET /addresses/{address}/total|Address total - Return the total balance of the requested address.|Missing|GET /addresses/{address}/total|No|Missing API|
|GET /addresses/{address}/utxos|Address UTXOs - Return all UTXOs at the requested address. Supports pagination.|Missing|GET /addresses/{address}/utxos|No|Missing API|
|GET /addresses/{address}/transactions|Address transactions - Return all transactions for the requested address. Supports pagination.|Missing|GET /addresses/{address}/transactions|No|Missing API|

## Cardano >> Pools

|Blockfrost API|Description|Current Yaci API|Future Yaci API (prefix = /api/v1/blockfrost)|Compatible|Identified Gaps|
|---|---|---|---|---|---|
|GET /pools|Pools list - Return the list of registered stake pools with pagination support.|Missing|GET /pools|No|Missing API|
|GET /pools/extended|Pools extended list - Return the extended list of registered stake pools with pagination support.|Missing|GET /pools/extended|No|Missing API|
|GET /pools/{pool_id}|Pool information - Return the details of the requested pool.|GET /api/v1/pools/{poolId}|GET /pools/{pool_id}|Partially|Need to verify field compatibility|
|GET /pools/{pool_id}/history|Pool history - Return the history of the requested pool. Supports pagination.|Missing|GET /pools/{pool_id}/history|No|Missing API|
|GET /pools/{pool_id}/metadata|Pool metadata - Return the metadata for the requested pool.|Missing|GET /pools/{pool_id}/metadata|No|Missing API|
|GET /pools/{pool_id}/relays|Pool relays - Return the relay configurations for the requested pool.|Missing|GET /pools/{pool_id}/relays|No|Missing API|
|GET /pools/{pool_id}/delegators|Pool delegators - Return all delegators for the requested pool. Supports pagination.|Missing|GET /pools/{pool_id}/delegators|No|Missing API|
|GET /pools/{pool_id}/blocks|Pool blocks - Return the blocks minted by the requested pool. Supports pagination.|GET /api/v1/blocks/pool/{poolId}|GET /pools/{pool_id}/blocks|Partially|Need to verify field compatibility and parameter placement|
|GET /pools/{pool_id}/updates|Pool updates - Return the update history for the requested pool. Supports pagination.|Missing|GET /pools/{pool_id}/updates|No|Missing API|

## Cardano >> Network

|Blockfrost API|Description|Current Yaci API|Future Yaci API (prefix = /api/v1/blockfrost)|Compatible|Identified Gaps|
|---|---|---|---|---|---|
|GET /network|Network information - Return the overall information about the Cardano network.|Missing|GET /network|No|Missing API|

## Cardano >> Mempool

| Blockfrost API      | Description                                                                        | Current Yaci API | Future Yaci API (prefix = /api/v1/blockfrost) | Compatible | Identified Gaps |
| ------------------- | ---------------------------------------------------------------------------------- | ---------------- | --------------------------------------------- | ---------- | --------------- |
| GET /mempool        | Mempool transactions - Return the list of transactions currently in the mempool.   | Missing          | GET /mempool                                  | No         | Missing API     |
| GET /mempool/{hash} | Mempool transaction - Return the details of a specific transaction in the mempool. | Missing          | GET /mempool/{hash}                           | No         | Missing API     |
