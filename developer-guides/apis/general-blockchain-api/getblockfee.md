---
description: >-
  This page explains how to use the getBlockFee method from the General
  Blockchain API
---

# getBlockFee

### Description

This method obtains the base and max priority fees for a chain

### Inputs

| Name     | Type        | Required | Description                 |
| -------- | ----------- | -------- | --------------------------- |
| `chains` | \[String!]! | ✅        | List of chain IDs to query. |

#### chains

**Type**: \[Chain!]!

**Allowed Values:**  An array of chain IDs from the list of supported [chains](supported-chains.md).

{% hint style="info" %}
This query only gets current heights, so it works on all the supported chains
{% endhint %}

### Response

| Field                  | Type   | Description                    |
| ---------------------- | ------ | ------------------------------ |
| `chain`                | String | The chain ID.                  |
| `baseFeePerGas`        | String | The base fee per gas.          |
| `maxPriorityFeePerGas` | String | The max priority fee per gas.  |
| `error`                | String | Error message if query failed. |

### Query Example

#### Query

```graphql
query GetBlockFee($chains: [String!]!) {
  getBlockFee(chains: $chains) {
    chain
    baseFeePerGas
    maxPriorityFeePerGas
    error
  }
}
```

#### Variables

```json
{
  "chains": ["CHAIN_0X1", "CHAIN_0X89", "CHAIN_0X38", "CHAIN_0X64"]
}
```

#### Curl

```bash
curl -X POST https://your-api-endpoint/graohql \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query GetAddressBalance($input: [ChainAddressTokenInput!]!) { getAddressBalance(input: $input) { chain address token balance error } }",
    "variables": {
      "chains": ["CHAIN_0X1", "CHAIN_0X89", "CHAIN_0X38", "CHAIN_0X64"]
    }
  }'
```

### Response example

```json
{
  "data": {
    "getBlockFee": [
      {
        "chain": "CHAIN_0X1",
        "baseFeePerGas": "0.185158901",
        "maxPriorityFeePerGas": "0.185158901",
        "error": null
      },
      {
        "chain": "CHAIN_0X89",
        "baseFeePerGas": "15.117275875",
        "maxPriorityFeePerGas": "15.117275875",
        "error": null
      },
      {
        "chain": "CHAIN_0X38",
        "baseFeePerGas": "0.0",
        "maxPriorityFeePerGas": "0.0",
        "error": null
      },
      {
        "chain": "CHAIN_0X64",
        "baseFeePerGas": "0.002893025",
        "maxPriorityFeePerGas": "0.002893025",
        "error": null
      }
    ]
  }
}
```
