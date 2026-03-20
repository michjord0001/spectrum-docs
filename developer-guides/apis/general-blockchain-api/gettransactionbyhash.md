---
description: >-
  This page explains how to use the getTransactionByHash method from the General
  Blockchain API
---

# getTransactionByHash

### Description

This method obtains the transaction by hash of the chains passed as parameters

### Inputs

| Name    | Type                | Required | Description                                                       |
| ------- | ------------------- | -------- | ----------------------------------------------------------------- |
| `input` | \[ChainHashInput!]! | ✅        | List of transaction queries with chain name and transaction hash. |

#### `ChainHashInput` Fields

| Name    | Type    | Required | Description |
| ------- | ------- | -------- | ----------- |
| `chain` | String! | ✅        | Chain ID.   |
| `hash`  | String! | ✅        | Block hash. |

#### chain

**Type**: Chain!

**Allowed Values:** A chain ID from the list of supported [chains](supported-chains.md).

{% hint style="warning" %}
This query requires archive data. While it works for all listed supported chains, some chains might fail for older transactions. These limited chains are marked in the list above.
{% endhint %}

#### hash

**Type**: String!\
\
**Allowed Values:** Any block hash as string

### Response

Returns a list of `ChainTransactionDetails` objects, each corresponding to a requested chain/transaction.

#### `ChainTransactionDetails`

| Field         | Type               | Description                                                  |
| ------------- | ------------------ | ------------------------------------------------------------ |
| `chain`       | String!            | The blockchain name.                                         |
| `hash`        | String             | The transaction hash.                                        |
| `transaction` | TransactionDetails | The detailed transaction information (type varies by chain). |
| `error`       | String             | Error message if fetching failed for this block.             |

#### `TransactionDetails` (Union)

The `transaction` field is a union type and can be one of the following types depending on the blockchain:

* `EVMTransactionDetails` (Ethereum-compatible chains)
* `SolanaTransactionDetails` (Solana)
* `TendermintTransactionDetails` (Cosmos and Tendermint chains)

You can view all the above schema details and experiment on our playground.

{% hint style="warning" %}
You can visit our graphQL schema or playground via **https://your-api-endpoint/playground** or on **https://spectrum-01.simplystaking.xyz/general\_blockchain\_api/playground**

Please note that experimental requests from **https://spectrum-01.simplystaking.xyz/general\_blockchain\_api/playground** WILL NOT WORK. You have to sign up and get your endpoint to get the playground to work.
{% endhint %}

### Query Example

#### Query

```graphql
query GetTransactionByHash($input: [ChainHashInput!]!) {
  getTransactionByHash(input: $input) {
    chain
    hash
    transaction {
      ... on EVMTransactionDetails {
        chain
        blockHash
        blockNumber
        from
        gas
        gasPrice
        maxPriorityFeePerGas
        maxFeePerGas
        hash
      }
      ... on SolanaTransactionDetails {
        chain
        blockTime
        meta {
          computeUnitsConsumed
          err
          fee
          innerInstructions {
            index
            instructions {
              accounts
              data
              programIdIndex
              stackHeight
            }
          }
        }
      }
      ... on TendermintTransactionDetails {
        chain
        tx_response {
          gas_used
          gas_wanted
          tx {
            body {
              memo
              timeout_height
            }
          }
          timestamp
          code
          txhash
        }
      }
    }
    
    error
  }
}
```

#### Variables

```json
{
  "input": [
    {
      "chain": "CHAIN_SOLANA_MAINNET",
      "hash": "2VDfSLfGL5s6aUYUCKj2BuRVrmRAVDxYDUBnKfj9XsdC5VoN8hVpPFCKA84FMpmQ3D6459Z6njUhxDMKif263H3F"
    },
    {
      "chain": "CHAIN_0X1",
      "hash": "0xe57793e686785c5b12c6c142b4803a19b3108684b67af64c4fa35ef84b78d101"
    },
    {
      "chain": "CHAIN_0X38",
      "hash": "0xadaa4ff36d846983c7f27b484929d882215f3d2d79c97b94749e37ae0feced8c"
    },
    {
      "chain": "CHAIN_OSMOSIS_1",
      "hash": "45EB63AD29E1D7CACCFCEAB244D5D3985DEF5D5023B054B1C9B7A727B59BD434"
    },
    {
      "chain": "CHAIN_NOBLE_1",
      "hash": "C22068769BC23BFE72FBDE0ACCFA4836BEF4D718929F04C3B9C33F52885C339A"
    }
  ]
}
```

#### Curl

```bash
curl -X POST https://your-api-endpoint/graphql \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query GetTransactionByHash($input: [ChainHashInput!]!) { getTransactionByHash(input: $input) { chain hash transaction { ... on EVMTransactionDetails { chain blockHash blockNumber from gas gasPrice maxPriorityFeePerGas maxFeePerGas hash } ... on SolanaTransactionDetails { chain blockTime meta { computeUnitsConsumed err fee innerInstructions { index instructions { accounts data programIdIndex stackHeight } } } } ... on TendermintTransactionDetails { chain tx_response { gas_used gas_wanted tx { body { memo timeout_height } } timestamp code txhash } } } error } }",
    "variables": {
      "input": [
        {
          "chain": "CHAIN_SOLANA_MAINNET",
          "hash": "2VDfSLfGL5s6aUYUCKj2BuRVrmRAVDxYDUBnKfj9XsdC5VoN8hVpPFCKA84FMpmQ3D6459Z6njUhxDMKif263H3F"
        },
        {
          "chain": "CHAIN_0X1",
          "hash": "0xe57793e686785c5b12c6c142b4803a19b3108684b67af64c4fa35ef84b78d101"
        },
        {
          "chain": "CHAIN_0X38",
          "hash": "0xadaa4ff36d846983c7f27b484929d882215f3d2d79c97b94749e37ae0feced8c"
        },
        {
          "chain": "CHAIN_OSMOSIS_1",
          "hash": "45EB63AD29E1D7CACCFCEAB244D5D3985DEF5D5023B054B1C9B7A727B59BD434"
        },
        {
          "chain": "CHAIN_NOBLE_1",
          "hash": "C22068769BC23BFE72FBDE0ACCFA4836BEF4D718929F04C3B9C33F52885C339A"
        }
      ]
    }
  }'

```

### Response example

```json
{
  "data": {
    "getTransactionByHash": [
      {
        "chain": "CHAIN_SOLANA_MAINNET",
        "hash": "2VDfSLfGL5s6aUYUCKj2BuRVrmRAVDxYDUBnKfj9XsdC5VoN8hVpPFCKA84FMpmQ3D6459Z6njUhxDMKif263H3F",
        "transaction": {
          "chain": "CHAIN_SOLANA_MAINNET",
          "blockTime": "1759485908",
          "meta": {
            "computeUnitsConsumed": "114762",
            "err": null,
            "fee": "5000",
            "innerInstructions": [
              {
                "index": "0",
                "instructions": [
                  {
                    "accounts": [
                      "11"
                    ],
                    "data": "84eT",
                    "programIdIndex": 13,
                    "stackHeight": 2
                  },
                  {
                    "accounts": [
                      "0",
                      "1"
                    ],
                    "data": "11119os1e9qSs2u7TsThXqkBSRVFxhmYaFKFZ1waB2X7armDmvK3p5GmLdUxYdg3h7QSrL",
                    "programIdIndex": 12,
                    "stackHeight": 2
                  },
                  {
                    "accounts": [
                      "1"
                    ],
                    "data": "P",
                    "programIdIndex": 13,
                    "stackHeight": 2
                  },
                  {
                    "accounts": [
                      "1",
                      "11"
                    ],
                    "data": "6cH2EaFpkizb6UQK28LLVFHwxB6diWvKovCc5z8Tp4B59",
                    "programIdIndex": 13,
                    "stackHeight": 2
                  }
                ]
              },
              {
                "index": "1",
                "instructions": [
                  {
                    "accounts": [
                      "21",
                      "14"
                    ],
                    "data": "2BfZXS1GQrCLYKfSSHGxWziZfgGAyj1VLmdEXiLvpgHyvF",
                    "programIdIndex": 22,
                    "stackHeight": 2
                  },
                  {
                    "accounts": [
                      "3",
                      "11",
                      "1",
                      "15"
                    ],
                    "data": "iqN8zai7wzaor",
                    "programIdIndex": 13,
                    "stackHeight": 2
                  },
                  {
                    "accounts": [
                      "2",
                      "17",
                      "4",
                      "0"
                    ],
                    "data": "hHxnEphKszCay",
                    "programIdIndex": 13,
                    "stackHeight": 2
                  },
                  {
                    "accounts": [
                      "2",
                      "17",
                      "5",
                      "0"
                    ],
                    "data": "gt5HsuxjLCF1f",
                    "programIdIndex": 13,
                    "stackHeight": 2
                  },
                  {
                    "accounts": [
                      "19"
                    ],
                    "data": "CTu2YvT3DVurkJGfs6YDcKejMAGsS15DoJcFVaBJF1RqvhZo8BFCDXDF1fmZ3wxgT9C3L1bkkPQaBb4Ejs9HgZBE83iTeGnv6WYELP33LdBWSHapt4JkbxDkZgEPxabvKQ4k7J2cJn9PPpPbB26AyTq3Adhf5VB7KqvRgSzumGSKdbFAfEWpCN2E3oizdHog35pVDbRygfYv2Pi33RqQqZeeKRwNftGNTy8BaAXjn1ZbEyAWp4WpPjurbRQfm2C5UUn3niimMAfMnDTSNBDowBCBWHP8Twj683kcWoPVq396ExaoYZpwF1i1vWV6M2rnQT3AELkeHGb5nrLyPCeiWcSiDz6XE181eHcujYfDJ6RsnySK6pBCgX4LHGzNcvS9ie41XK4VZTYztUsr1RTQEXvBaHCjwV1MGMojfffoFoUu13TV6mfWSrevaziPnXkq2KG91dg3bE8d3aktTUcDQiy8oFjj7MvrHhwg2t9BGHLje5SSAHupMeGRDFQZyM3Ja1W8EL6pY7fcrTdGMPkBgtXHabgnNKdhxjLs",
                    "programIdIndex": 14,
                    "stackHeight": 2
                  }
                ]
              }
            ]
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X1",
        "hash": "0xe57793e686785c5b12c6c142b4803a19b3108684b67af64c4fa35ef84b78d101",
        "transaction": {
          "chain": "CHAIN_0X1",
          "blockHash": "0x619f210fad18b7356aaa53877a7fe08d7c79d9d86a78b1dd6426849c772a2e93",
          "blockNumber": "0x166875e",
          "from": "0xe9b111f6a16f91c5917c872ae13f6685a18c784b",
          "gas": "0x5208",
          "gasPrice": "0xc00c64a",
          "maxPriorityFeePerGas": null,
          "maxFeePerGas": null,
          "hash": "0xe57793e686785c5b12c6c142b4803a19b3108684b67af64c4fa35ef84b78d101"
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X38",
        "hash": "0xadaa4ff36d846983c7f27b484929d882215f3d2d79c97b94749e37ae0feced8c",
        "transaction": null,
        "error": "Transaction not found for chain CHAIN_0X38 with hash 0xadaa4ff36d846983c7f27b484929d882215f3d2d79c97b94749e37ae0feced8c"
      },
      {
        "chain": "CHAIN_OSMOSIS_1",
        "hash": "45EB63AD29E1D7CACCFCEAB244D5D3985DEF5D5023B054B1C9B7A727B59BD434",
        "transaction": {
          "chain": "CHAIN_OSMOSIS_1",
          "tx_response": {
            "gas_used": "277894",
            "gas_wanted": "500000",
            "tx": {
              "body": {
                "memo": "",
                "timeout_height": "0"
              }
            },
            "timestamp": "2025-10-03T10:06:07Z",
            "code": 0,
            "txhash": "45EB63AD29E1D7CACCFCEAB244D5D3985DEF5D5023B054B1C9B7A727B59BD434"
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_NOBLE_1",
        "hash": "C22068769BC23BFE72FBDE0ACCFA4836BEF4D718929F04C3B9C33F52885C339A",
        "transaction": {
          "chain": "CHAIN_NOBLE_1",
          "tx_response": {
            "gas_used": "383186",
            "gas_wanted": "536474",
            "tx": {
              "body": {
                "memo": "Golden Ratio Staking linktr.ee/GoldenRatioStaking | hermes 1.13.2 (https://hermes.informal.systems)",
                "timeout_height": "0"
              }
            },
            "timestamp": "2025-10-03T10:05:43Z",
            "code": 0,
            "txhash": "C22068769BC23BFE72FBDE0ACCFA4836BEF4D718929F04C3B9C33F52885C339A"
          }
        },
        "error": null
      }
    ]
  }
}
```
