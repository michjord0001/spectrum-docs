---
description: >-
  This page outlines the credit cost per RPC method on EVM chains. All costs
  shown are per request.
---

# 🪙 Spectrum Credit Usage

{% hint style="info" %}
Note: Costs may change over time.&#x20;
{% endhint %}

#### Debug Methods

| Method                     | Credits |
| -------------------------- | ------: |
| `debug_traceBlockByHash`   |     100 |
| `debug_traceBlockByNumber` |     100 |
| `debug_traceTransaction`   |     100 |

#### Core Ethereum (`eth_*`) Methods

| Method                                    | Credits |
| ----------------------------------------- | ------: |
| `eth_accounts`                            |      50 |
| `eth_blobBaseFee`                         |      50 |
| `eth_blockNumber`                         |      50 |
| `eth_call`                                |      50 |
| `eth_chainId`                             |      50 |
| `eth_coinbase`                            |      50 |
| `eth_createAccessList`                    |      50 |
| `eth_estimateGas`                         |      50 |
| `eth_feeHistory`                          |      50 |
| `eth_gasPrice`                            |      50 |
| `eth_getBalance`                          |      50 |
| `eth_getBlockByHash`                      |      50 |
| `eth_getBlockByNumber`                    |      50 |
| `eth_getBlockReceipts`                    |      50 |
| `eth_getBlockTransactionCountByHash`      |      50 |
| `eth_getBlockTransactionCountByNumber`    |      50 |
| `eth_getCode`                             |      50 |
| `eth_getLogs`                             |      50 |
| `eth_getProof`                            |      50 |
| `eth_getStorageAt`                        |      50 |
| `eth_getTransactionByBlockHashAndIndex`   |      50 |
| `eth_getTransactionByBlockNumberAndIndex` |      50 |
| `eth_getTransactionByHash`                |      50 |
| `eth_getTransactionCount`                 |      50 |
| `eth_getTransactionReceipt`               |      50 |
| `eth_getUncleByBlockHashAndIndex`         |      50 |
| `eth_getUncleByBlockNumberAndIndex`       |      50 |
| `eth_getUncleCountByBlockHash`            |      50 |
| `eth_getUncleCountByBlockNumber`          |      50 |
| `eth_getWork`                             |      50 |
| `eth_hashrate`                            |      50 |
| `eth_maxPriorityFeePerGas`                |      50 |
| `eth_mining`                              |      50 |
| `eth_protocolVersion`                     |      50 |
| `eth_sendRawTransaction`                  |      50 |
| `eth_sendTransaction`                     |      50 |
| `eth_sign`                                |      50 |
| `eth_submitWork`                          |      50 |
| `eth_syncing`                             |      50 |

#### Filters & Subscriptions

| Method                            | Credits |
| --------------------------------- | ------: |
| `eth_getFilterChanges`            |      50 |
| `eth_getFilterLogs`               |      50 |
| `eth_newBlockFilter`              |      50 |
| `eth_newFilter`                   |      50 |
| `eth_newPendingTransactionFilter` |      50 |
| `eth_uninstallFilter`             |      50 |
| `eth_subscribe`                   |      50 |
| `eth_subscription`                |      50 |
| `eth_unsubscribe`                 |      50 |

#### Trace Methods

| Method              | Credits |
| ------------------- | ------: |
| `trace_block`       |      50 |
| `trace_call`        |      50 |
| `trace_callMany`    |      50 |
| `trace_filter`      |      50 |
| `trace_transaction` |      50 |

#### Network (`net_*`) Methods

| Method          | Credits |
| --------------- | ------: |
| `net_listening` |      50 |
| `net_peerCount` |      50 |
| `net_version`   |      50 |

#### Web3 Methods

| Method               | Credits |
| -------------------- | ------: |
| `web3_clientVersion` |      50 |

#### Other

| Method  | Credits |
| ------- | ------: |
| `other` |      50 |

### Notes

* Credit costs are applied per request
* Debug and trace methods are more computationally expensive
* Costs may change over time
