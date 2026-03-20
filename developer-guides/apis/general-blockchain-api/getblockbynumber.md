---
description: >-
  This page explains how to use the getBlockByNumber method from the General
  Blockchain API
---

# getBlockByNumber

### Description

This method obtains the block by number of the chains passed as parameters

### Inputs

| Name    | Type                       | Required | Description                                             |
| ------- | -------------------------- | -------- | ------------------------------------------------------- |
| `input` | \[ChainBlockNumberInput!]! | ✅        | List of block queries with chain name and block number. |

#### `ChainBlockNumberInput` Fields

| Name    | Type    | Required | Description             |
| ------- | ------- | -------- | ----------------------- |
| `chain` | String! | ✅        | Chain ID.               |
| `block` | String! | ✅        | Block number or height. |

#### chain

**Type**: Chain!\
\
**Allowed Values:** A chain ID from the list of supported [chains](supported-chains.md).

{% hint style="warning" %}
This query requires archive data. While it works for all listed supported chains, some chains might fail for older blocks. These limited chains are marked in the list above.
{% endhint %}

#### block

**Type**: String!\
\
**Allowed Values:** Any block height or number as string

### Response

Returns a list of `ChainBlockDetails` objects, each corresponding to a requested chain/block.

#### `ChainBlockDetails`

| Field    | Type         | Description                                            |
| -------- | ------------ | ------------------------------------------------------ |
| `chain`  | String!      | The blockchain name.                                   |
| `height` | String       | The block number or height.                            |
| `hash`   | String       | The block hash.                                        |
| `block`  | BlockDetails | The detailed block information (type varies by chain). |
| `error`  | String       | Error message if fetching failed for this block.       |

#### `BlockDetails` (Union)

The `block` field is a union type and can be one of the following types depending on the blockchain:

* `EVMBlockDetails` (Ethereum-compatible chains)
* `BitcoinBlockDetails` (Bitcoin)
* `SolanaBlockDetails` (Solana)
* `TendermintBlockDetails` (Cosmos and Tendermint chains)

You can view all the above schema details and experiment on our playground.

{% hint style="warning" %}
You can visit our graphQL schema or playground via **https://your-api-endpoint/playground** or on **https://spectrum-01.simplystaking.xyz/general\_blockchain\_api/playground**

Please note that experimental requests from **https://spectrum-01.simplystaking.xyz/general\_blockchain\_api/playground** WILL NOT WORK. You have to sign up and get your endpoint to get the playground to work.
{% endhint %}

### Query Example

#### Query

```graphql
query getBlockByNumber($input: [ChainBlockNumberInput!]!) {
  getBlockByNumber(input: $input) {
    chain
    height
    block {
      ... on EVMBlockDetails {
        chain
        baseFeePerGas
        blobGasUsed
        gasUsed
        hash
        number
      }
      ... on BitcoinBlockDetails {
        chain
        hash
        confirmations
        merkleroot
        previousblockhash
      }
      ... on SolanaBlockDetails {
        chain
        blockHeight
        blockTime
        blockhash
        parentSlot
        previousBlockhash
      }
      ... on TendermintBlockDetails {
        chain
        header {
          version {
            block
            app
          }
          chain_id
          height
          time
          last_block_id {
            hash
            part_set_header {
              total
              hash
            }
          }
          last_commit_hash
          data_hash
          evidence_hash
          proposer_address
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
        "chain": "CHAIN_0X1",
        "block": "23496397",
      },
      {
        "chain": "CHAIN_SOLANA_MAINNET",
        "block": "370889831",
      },
      {
        "chain": "CHAIN_0X89",
        "block": "77203578",
      },
      {
        "chain": "CHAIN_0X38",
        "block": "63294166",
      },
      {
        "chain": "CHAIN_BITCOIN_MAINNET",
        "block": "917485",
      },
      {
        "chain": "CHAIN_COSMOSHUB_4",
        "block": "27798981",
      },
      {
        "chain": "CHAIN_NOBLE_1",
        "block": "36143686",
      }
    ]
}
```

#### Curl

```bash
curl -X POST https://your-api-endpoint/graphql \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query getBlockByNumber($input: [ChainBlockNumberInput!]!) { getBlockByNumber(input: $input) { chain height block { ... on EVMBlockDetails { chain baseFeePerGas blobGasUsed gasUsed hash number } ... on BitcoinBlockDetails { chain hash confirmations merkleroot previousblockhash } ... on SolanaBlockDetails { chain blockHeight blockTime blockhash parentSlot previousBlockhash } ... on TendermintBlockDetails { chain header { version { block app } chain_id height time last_block_id { hash part_set_header { total hash } } last_commit_hash data_hash evidence_hash proposer_address } } } error } }",
    "variables": {
      "input": [
        {
          "chain": "CHAIN_0X1",
          "block": "23496397",
        },
        {
          "chain": "CHAIN_SOLANA_MAINNET",
          "block": "370889831",
        },
        {
          "chain": "CHAIN_0X89",
          "block": "77203578",
        },
        {
          "chain": "CHAIN_0X38",
          "block": "63294166",
        },
        {
          "chain": "CHAIN_BITCOIN_MAINNET",
          "block": "917485",
        },
        {
          "chain": "CHAIN_COSMOSHUB_4",
          "block": "27798981",
        },
        {
          "chain": "CHAIN_NOBLE_1",
          "block": "36143686",
        }
      ]
    }
  }'
```

### Response example

```json
{
  "data": {
    "getBlockByNumber": [
      {
        "chain": "CHAIN_0X1",
        "height": "23496397",
        "block": {
          "chain": "CHAIN_0X1",
          "baseFeePerGas": "0xdc35e66",
          "blobGasUsed": "0xc0000",
          "gasUsed": "0x143658b",
          "hash": "0xe305c4089d540324fff0d34be9fdbf90249188d7c9d98a5af4c964175de84479",
          "number": "0x16686cd"
        },
        "error": null
      },
      {
        "chain": "CHAIN_SOLANA_MAINNET",
        "height": "370889831",
        "block": {
          "chain": "CHAIN_SOLANA_MAINNET",
          "blockHeight": "349059253",
          "blockTime": "1759484169",
          "blockhash": "6fRSbHrZUQvWcJ8CkMwnkyaK74CfjoL8brnU2ticoXCU",
          "parentSlot": "370889830",
          "previousBlockhash": "HWYrM1g3kL2Gec4TDRW5xpHkRkCfHwx9BKCed2NsCFtz"
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X89",
        "height": "77203578",
        "block": {
          "chain": "CHAIN_0X89",
          "baseFeePerGas": "0x491782060",
          "blobGasUsed": null,
          "gasUsed": "0x103092d",
          "hash": "0xa1695a59541e72639f34a9bbe4ff0345bb7e80f4dfac592c08cf13833592a8aa",
          "number": "0x49a087a"
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X38",
        "height": "63294166",
        "block": {
          "chain": "CHAIN_0X38",
          "baseFeePerGas": "0x0",
          "blobGasUsed": "0x0",
          "gasUsed": "0x1cc5597",
          "hash": "0x2c565b907fe803ac36fe15f7e9364e3bd9d108375497873c684bbae1dda3f8b8",
          "number": "0x3c5cad6"
        },
        "error": null
      },
      {
        "chain": "CHAIN_BITCOIN_MAINNET",
        "height": "917485",
        "block": {
          "chain": "CHAIN_BITCOIN_MAINNET",
          "hash": "000000000000000000008821ef71d5916c449073616cebf8fc8ca5ca6c8dc8ec",
          "confirmations": "1",
          "merkleroot": "01e534b27b1ff8b8c2c7df6231ccc7d5b3cdf41bfa25fb3de042df3a86047666",
          "previousblockhash": "00000000000000000001594e65f1ff81d66c910248451e441468520729520e45"
        },
        "error": null
      },
      {
        "chain": "CHAIN_COSMOSHUB_4",
        "height": "27798981",
        "block": {
          "chain": "CHAIN_COSMOSHUB_4",
          "header": {
            "version": {
              "block": "11",
              "app": null
            },
            "chain_id": "cosmoshub-4",
            "height": "27798981",
            "time": "2025-10-03T09:36:13.720855387Z",
            "last_block_id": {
              "hash": "F0DF4A33CC90A0CB8F84154E1F7EEEFCE3BD2E8248358B49018682F52516D874",
              "part_set_header": null
            },
            "last_commit_hash": "541992634887300594B8E0F763EA82C7C617EA1BA01015B3F299ACE6B10F36C1",
            "data_hash": "4256397F5318C5A1ABEDF982F8B30539059AB2B3F654CB95188B2FBBC6E1B9DE",
            "evidence_hash": "E3B0C44298FC1C149AFBF4C8996FB92427AE41E4649B934CA495991B7852B855",
            "proposer_address": "39EAD95102132963B257E366FC98521E74DFC690"
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_NOBLE_1",
        "height": "36143686",
        "block": {
          "chain": "CHAIN_NOBLE_1",
          "header": {
            "version": {
              "block": "11",
              "app": null
            },
            "chain_id": "noble-1",
            "height": "36143686",
            "time": "2025-10-03T09:36:20.242943904Z",
            "last_block_id": {
              "hash": "0FB87E11F2BA66814A720A56E2A635680B8FCE1926E6B99D63E73AF753A48104",
              "part_set_header": null
            },
            "last_commit_hash": "1984772C9C7CF3E59BE842F5832541AE2E2767DB44F6A060E15CA50EB6AECDE5",
            "data_hash": "E3B0C44298FC1C149AFBF4C8996FB92427AE41E4649B934CA495991B7852B855",
            "evidence_hash": "E3B0C44298FC1C149AFBF4C8996FB92427AE41E4649B934CA495991B7852B855",
            "proposer_address": "803A0CA0955CAB56BFFABA10DA118BF9B9B149F5"
          }
        },
        "error": null
      }
    ]
  }
}
```
