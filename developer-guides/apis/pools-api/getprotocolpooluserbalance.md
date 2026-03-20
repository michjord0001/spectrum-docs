---
description: >-
  This page explains how to use the getProtocolPoolUserBalance method from the
  Pools API
---

# getProtocolPoolUserBalance

### Description

This method obtains the user balance in a pool from a protocol on a chain

### Inputs

| Name    | Type                              | Required | Description                                                        |
| ------- | --------------------------------- | -------- | ------------------------------------------------------------------ |
| `input` | \[ProtocolPoolUserBalanceInput!]! | ✅        | List of queries with chain ID, protocol and pool and user address. |

#### `ProtocolPoolUserBalanceInput` Fields

| Name       | Type      | Required | Description                              |
| ---------- | --------- | -------- | ---------------------------------------- |
| `chain`    | Chain!    | ✅        | Chain ID.                                |
| `protocol` | Protocol! | ✅        | The protocol name                        |
| `pool`     | String!   | ✅        | The pool address or name on the protocol |
| `address`  | String!   | ✅        | The address to query                     |

#### chain

**Type**: Chain!

**Allowed Values:**  A chain ID from the list of supported [chains](supported-pools.md).

#### protocol

**Type**: Protocol!

**Allowed Values:**  A protocol from the list of supported [protocols](supported-pools.md) for the given chain.

#### pool

**Type**: String

**Allowed Values:**  A pool from the list of supported [pools](supported-pools.md) for the given protocol and chain.

#### address

**Type**: String!

**Allowed Values:**  The address of the account to query.

### Response

| Field      | Type   | Description                    |
| ---------- | ------ | ------------------------------ |
| `chain`    | String | The chain ID.                  |
| `protocol` | String | The protocol.                  |
| `pool`     | String | The pool.                      |
| `apy`      | String | The current APY.               |
| `error`    | String | Error message if query failed. |

### Query Example

#### Query

```graphql
query GetProtocolPoolUserBalance($input: [ProtocolPoolUserBalanceInput!]!) {
  getProtocolPoolUserBalance(input: $input) {
    chain
    protocol
    pool
    balance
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
      "pool": "USDC",
      "protocol": "AAVE",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    },
    {
      "chain": "CHAIN_0XA",
      "pool": "USDC",
      "protocol": "AAVE",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    },
    {
      "chain": "CHAIN_0X2105",
      "pool": "USDC",
      "protocol": "AAVE",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    },
    {
      "chain": "CHAIN_0XA4B1",
      "pool": "USDC",
      "protocol": "AAVE",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    },
    {
      "chain": "CHAIN_0X89",
      "pool": "USDC",
      "protocol": "AAVE",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    },
    {
      "chain": "CHAIN_0XA86A",
      "pool": "USDC",
      "protocol": "AAVE",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    },
    {
      "chain": "CHAIN_0X1",
      "pool": "0xc3d688B66703497DAA19211EEdff47f25384cdc3",
      "protocol": "COMPOUNDV3",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    },
    {
      "chain": "CHAIN_0XA",
      "pool": "0x2e44e174f7D53F0212823acC11C01A11d58c5bCB",
      "protocol": "COMPOUNDV3",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    },
    {
      "chain": "CHAIN_0X2105",
      "pool": "0xb125E6687d4313864e53df431d5425969c15Eb2F",
      "protocol": "COMPOUNDV3",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    },
    {
      "chain": "CHAIN_0XA4B1",
      "pool": "0x9c4ec768c28520B50860ea7a15bd7213a9fF58bf",
      "protocol": "COMPOUNDV3",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    },
    {
      "chain": "CHAIN_0X89",
      "pool": "0xF25212E676D1F7F89Cd72fFEe66158f541246445",
      "protocol": "COMPOUNDV3",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    },
    {
      "chain": "CHAIN_0X38",
      "pool": "pancake-cow-bsc-usdc-wbnb-vault",
      "protocol": "BEEFY",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    },
    {
      "chain": "CHAIN_0XA86A",
      "pool": "euler-avax-re7labs-usdc",
      "protocol": "BEEFY",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    },
    {
      "chain": "CHAIN_0X89",
      "pool": "morpho-compound-usdc",
      "protocol": "BEEFY",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    },
    {
      "chain": "CHAIN_0X1",
      "pool": "0xBe53A109B494E5c9f97b9Cd39Fe969BE68BF6204",
      "protocol": "YEARN",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    },
    {
      "chain": "CHAIN_0XA4B1",
      "pool": "0x9FA306b1F4a6a83FEC98d8eBbaBEDfF78C407f6B",
      "protocol": "YEARN",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    },
    {
      "chain": "CHAIN_HYPERLIQUID_MAINNET",
      "pool": "0x5555555555555555555555555555555555555555",
      "protocol": "HYPERLEND",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    },
    {
      "chain": "CHAIN_HYPERLIQUID_MAINNET",
      "pool": "0xdfc24b077bc1425ad1dea75bcb6f8158e10df303",
      "protocol": "HYPERLIQUID",
      "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
    }
  ]
}

```

#### Curl

```bash
curl -X POST https://your-graphql-endpoint.com/graphql \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query GetProtocolPoolUserBalance($input: [ProtocolPoolUserBalanceInput!]!) { getProtocolPoolUserBalance(input: $input) { chain protocol pool balance error } }",
    "variables": {
    "input": [
        {
          "chain": "CHAIN_0X1",
          "pool": "USDC",
          "protocol": "AAVE",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        },
        {
          "chain": "CHAIN_0XA",
          "pool": "USDC",
          "protocol": "AAVE",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        },
        {
          "chain": "CHAIN_0X2105",
          "pool": "USDC",
          "protocol": "AAVE",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        },
        {
          "chain": "CHAIN_0XA4B1",
          "pool": "USDC",
          "protocol": "AAVE",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        },
        {
          "chain": "CHAIN_0X89",
          "pool": "USDC",
          "protocol": "AAVE",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        },
        {
          "chain": "CHAIN_0XA86A",
          "pool": "USDC",
          "protocol": "AAVE",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        },
        {
          "chain": "CHAIN_0X1",
          "pool": "0xc3d688B66703497DAA19211EEdff47f25384cdc3",
          "protocol": "COMPOUNDV3",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        },
        {
          "chain": "CHAIN_0XA",
          "pool": "0x2e44e174f7D53F0212823acC11C01A11d58c5bCB",
          "protocol": "COMPOUNDV3",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        },
        {
          "chain": "CHAIN_0X2105",
          "pool": "0xb125E6687d4313864e53df431d5425969c15Eb2F",
          "protocol": "COMPOUNDV3",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        },
        {
          "chain": "CHAIN_0XA4B1",
          "pool": "0x9c4ec768c28520B50860ea7a15bd7213a9fF58bf",
          "protocol": "COMPOUNDV3",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        },
        {
          "chain": "CHAIN_0X89",
          "pool": "0xF25212E676D1F7F89Cd72fFEe66158f541246445",
          "protocol": "COMPOUNDV3",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        },
        {
          "chain": "CHAIN_0X38",
          "pool": "pancake-cow-bsc-usdc-wbnb-vault",
          "protocol": "BEEFY",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        },
        {
          "chain": "CHAIN_0XA86A",
          "pool": "euler-avax-re7labs-usdc",
          "protocol": "BEEFY",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        },
        {
          "chain": "CHAIN_0X89",
          "pool": "morpho-compound-usdc",
          "protocol": "BEEFY",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        },
        {
          "chain": "CHAIN_0X1",
          "pool": "0xBe53A109B494E5c9f97b9Cd39Fe969BE68BF6204",
          "protocol": "YEARN",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        },
        {
          "chain": "CHAIN_0XA4B1",
          "pool": "0x9FA306b1F4a6a83FEC98d8eBbaBEDfF78C407f6B",
          "protocol": "YEARN",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        },
        {
          "chain": "CHAIN_HYPERLIQUID_MAINNET",
          "pool": "0x5555555555555555555555555555555555555555",
          "protocol": "HYPERLEND",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        },
        {
          "chain": "CHAIN_HYPERLIQUID_MAINNET",
          "pool": "0xdfc24b077bc1425ad1dea75bcb6f8158e10df303",
          "protocol": "HYPERLIQUID",
          "address": "0xdB20A894d2CDEa7F6AA288188f826F18bB2082DD"
        }
      ]
    }
  }'

```

### Response example

```json
{
  "data": {
    "getProtocolPoolUserBalance": [
      {
        "chain": "CHAIN_0X1",
        "protocol": "AAVE",
        "pool": "USDC",
        "balance": {
          "USDC": 1.010508,
          "USD": 1.010316508734
        },
        "error": null
      },
      {
        "chain": "CHAIN_0XA",
        "protocol": "AAVE",
        "pool": "USDC",
        "balance": {
          "USDC": 0,
          "USD": 0
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X2105",
        "protocol": "AAVE",
        "pool": "USDC",
        "balance": {
          "USDC": 2.025413,
          "USD": 2.02499695991567
        },
        "error": null
      },
      {
        "chain": "CHAIN_0XA4B1",
        "protocol": "AAVE",
        "pool": "USDC",
        "balance": {
          "USDC": 0,
          "USD": 0
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X89",
        "protocol": "AAVE",
        "pool": "USDC",
        "balance": {
          "USDC": 0,
          "USD": 0
        },
        "error": null
      },
      {
        "chain": "CHAIN_0XA86A",
        "protocol": "AAVE",
        "pool": "USDC",
        "balance": {
          "USDC": 0,
          "USD": 0
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X1",
        "protocol": "COMPOUNDV3",
        "pool": "0xc3d688B66703497DAA19211EEdff47f25384cdc3",
        "balance": {
          "USDC": 1.008356,
          "USD": 1.00801116241512
        },
        "error": null
      },
      {
        "chain": "CHAIN_0XA",
        "protocol": "COMPOUNDV3",
        "pool": "0x2e44e174f7D53F0212823acC11C01A11d58c5bCB",
        "balance": {
          "USDC": 0,
          "USD": 0
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X2105",
        "protocol": "COMPOUNDV3",
        "pool": "0xb125E6687d4313864e53df431d5425969c15Eb2F",
        "balance": {
          "USDC": 0,
          "USD": 0
        },
        "error": null
      },
      {
        "chain": "CHAIN_0XA4B1",
        "protocol": "COMPOUNDV3",
        "pool": "0x9c4ec768c28520B50860ea7a15bd7213a9fF58bf",
        "balance": {
          "USDC": 0,
          "USD": 0
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X89",
        "protocol": "COMPOUNDV3",
        "pool": "0xF25212E676D1F7F89Cd72fFEe66158f541246445",
        "balance": {
          "USDC": 0,
          "USD": 0
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X38",
        "protocol": "BEEFY",
        "pool": "pancake-cow-bsc-usdc-wbnb-vault",
        "balance": {
          "mooBeefyPancakeUSDC-WBNB": 0,
          "USD": null
        },
        "error": null
      },
      {
        "chain": "CHAIN_0XA86A",
        "protocol": "BEEFY",
        "pool": "euler-avax-re7labs-usdc",
        "balance": {
          "USDC": 0,
          "USD": 0
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X89",
        "protocol": "BEEFY",
        "pool": "morpho-compound-usdc",
        "balance": {
          "USDC": 0,
          "USD": 0
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X1",
        "protocol": "YEARN",
        "pool": "0xBe53A109B494E5c9f97b9Cd39Fe969BE68BF6204",
        "balance": {
          "USDC": 2.022617,
          "USD": 2.021836269838
        },
        "error": null
      },
      {
        "chain": "CHAIN_0XA4B1",
        "protocol": "YEARN",
        "pool": "0x9FA306b1F4a6a83FEC98d8eBbaBEDfF78C407f6B",
        "balance": {
          "USDC": 1.024626,
          "USD": 1.024230494364
        },
        "error": null
      },
      {
        "chain": "CHAIN_HYPERLIQUID_MAINNET",
        "protocol": "HYPERLEND",
        "pool": "0x5555555555555555555555555555555555555555",
        "balance": {
          "WHYPE": 0.20134378791458657
        },
        "error": null
      },
      {
        "chain": "CHAIN_HYPERLIQUID_MAINNET",
        "protocol": "HYPERLIQUID",
        "pool": "0xdfc24b077bc1425ad1dea75bcb6f8158e10df303",
        "balance": {
          "USDC": 10.083708,
          "USD": 10.079815688712
        },
        "error": null
      }
    ]
  }
}
```

