---
description: >-
  This page explains how to use the getProtocolPoolDetails method from the Pools
  API
---

# getProtocolPoolDetails

### Description

This method obtains the details (APY and TVL) of a pool from a protocol on a chain

### Inputs

| Name    | Type                   | Required | Description                                       |
| ------- | ---------------------- | -------- | ------------------------------------------------- |
| `input` | \[ProtocolPoolInput!]! | ✅        | List of queries with chain ID, protocol and pool. |

#### `ProtocolPoolInput` Fields

| Name       | Type      | Required | Description                              |
| ---------- | --------- | -------- | ---------------------------------------- |
| `chain`    | Chain!    | ✅        | Chain ID.                                |
| `protocol` | Protocol! | ✅        | The protocol name                        |
| `pool`     | String    | ✅        | The pool address or name on the protocol |

#### chain

**Type**: Chain!

**Allowed Values:**  A chain ID from the list of supported [chains](supported-pools.md).

#### protocol

**Type**: Protocol!

**Allowed Values:**  A protocol from the list of supported [protocols](supported-pools.md) for the given chain.

#### pool

**Type**: String

**Allowed Values:**  A pool from the list of supported [pools](supported-pools.md) for the given protocol and chain.

### Response

| Field      | Type      | Description                    |
| ---------- | --------- | ------------------------------ |
| `chain`    | Chain     | The chain ID.                  |
| `protocol` | Protocol  | The protocol.                  |
| `pool`     | String    | The pool.                      |
| `apy`      | APYResult | The current APY.               |
| `tvl`      | TVLResult | The current TVL                |
| `error`    | String    | Error message if query failed. |

#### `APYResult` Fields

| Name       | Type   | Description       |
| ---------- | ------ | ----------------- |
| `baseApy`  | String | The base APY      |
| `extraApy` | String | An extra APY      |
| `totalApy` | String | Total + extra APY |

#### `TVLResult` Fields

| Name         | Type | Description                                                |
| ------------ | ---- | ---------------------------------------------------------- |
| `underlying` | JSON | An object with underlying tokens and amounts in that token |
| `totals`     | JSON | An object with totals from the underlying assets           |

### Query Example

#### Query

```graphql
query GetProtocolPoolDetails($input: [ProtocolPoolChainInput!]!) {
  getProtocolPoolDetails(input: $input) {
    chain
    protocol
    pool
    apy {
      baseApy
      extraApy
      totalApy
    }
    tvl {
      underlying
      totals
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
      "pool": "USDC",
      "protocol": "AAVE"
    },
    {
      "chain": "CHAIN_0XA",
      "pool": "USDC",
      "protocol": "AAVE"
    },
    {
      "chain": "CHAIN_0X2105",
      "pool": "USDC",
      "protocol": "AAVE"
    },
    {
      "chain": "CHAIN_0XA4B1",
      "pool": "USDC",
      "protocol": "AAVE"
    },
    {
      "chain": "CHAIN_0X89",
      "pool": "USDC",
      "protocol": "AAVE"
    },
    {
      "chain": "CHAIN_0XA86A",
      "pool": "USDC",
      "protocol": "AAVE"
    },
    {
      "chain": "CHAIN_0X1",
      "pool": "0xc3d688B66703497DAA19211EEdff47f25384cdc3",
      "protocol": "COMPOUNDV3"
    },
    {
      "chain": "CHAIN_0XA",
      "pool": "0x2e44e174f7D53F0212823acC11C01A11d58c5bCB",
      "protocol": "COMPOUNDV3"
    },
    {
      "chain": "CHAIN_0X2105",
      "pool": "0xb125E6687d4313864e53df431d5425969c15Eb2F",
      "protocol": "COMPOUNDV3"
    },
    {
      "chain": "CHAIN_0XA4B1",
      "pool": "0x9c4ec768c28520B50860ea7a15bd7213a9fF58bf",
      "protocol": "COMPOUNDV3"
    },
    {
      "chain": "CHAIN_0X89",
      "pool": "0xF25212E676D1F7F89Cd72fFEe66158f541246445",
      "protocol": "COMPOUNDV3"
    },
    {
      "chain": "CHAIN_0X38",
      "pool": "pancake-cow-bsc-usdc-wbnb-vault",
      "protocol": "BEEFY"
    },
    {
      "chain": "CHAIN_0XA86A",
      "pool": "euler-avax-re7labs-usdc",
      "protocol": "BEEFY"
    },
    {
      "chain": "CHAIN_0X89",
      "pool": "morpho-compound-usdc",
      "protocol": "BEEFY"
    },
    {
      "chain": "CHAIN_0X1",
      "pool": "0xBe53A109B494E5c9f97b9Cd39Fe969BE68BF6204",
      "protocol": "YEARN"
    },
    {
      "chain": "CHAIN_0XA4B1",
      "pool": "0x9FA306b1F4a6a83FEC98d8eBbaBEDfF78C407f6B",
      "protocol": "YEARN"
    },
    {
      "chain": "CHAIN_HYPERLIQUID_MAINNET",
      "pool": "0x5555555555555555555555555555555555555555",
      "protocol": "HYPERLEND"
    },
    {
      "chain": "CHAIN_HYPERLIQUID_MAINNET",
      "pool": "0xdfc24b077bc1425ad1dea75bcb6f8158e10df303",
      "protocol": "HYPERLIQUID"
    }   
  ]
}
```

#### Curl

```bash
curl -X POST https://your-graphql-endpoint.com/graphql \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query getProtocolPoolDetails($input: [ProtocolPoolChainInput!]!) { getProtocolPoolDetails(input: $input) { chain protocol pool apy { baseApy extraApy totalApy } tvl { underlying totals } error } }",
    "variables": {
      "input": [
        { "chain": "CHAIN_0X1", "pool": "USDC", "protocol": "AAVE" },
        { "chain": "CHAIN_0XA", "pool": "USDC", "protocol": "AAVE" },
        { "chain": "CHAIN_0X2105", "pool": "USDC", "protocol": "AAVE" },
        { "chain": "CHAIN_0XA4B1", "pool": "USDC", "protocol": "AAVE" },
        { "chain": "CHAIN_0X89", "pool": "USDC", "protocol": "AAVE" },
        { "chain": "CHAIN_0XA86A", "pool": "USDC", "protocol": "AAVE" },
        { "chain": "CHAIN_0X1", "pool": "0xc3d688B66703497DAA19211EEdff47f25384cdc3", "protocol": "COMPOUNDV3" },
        { "chain": "CHAIN_0XA", "pool": "0x2e44e174f7D53F0212823acC11C01A11d58c5bCB", "protocol": "COMPOUNDV3" },
        { "chain": "CHAIN_0X2105", "pool": "0xb125E6687d4313864e53df431d5425969c15Eb2F", "protocol": "COMPOUNDV3" },
        { "chain": "CHAIN_0XA4B1", "pool": "0x9c4ec768c28520B50860ea7a15bd7213a9fF58bf", "protocol": "COMPOUNDV3" },
        { "chain": "CHAIN_0X89", "pool": "0xF25212E676D1F7F89Cd72fFEe66158f541246445", "protocol": "COMPOUNDV3" },
        { "chain": "CHAIN_0X38", "pool": "pancake-cow-bsc-usdc-wbnb-vault", "protocol": "BEEFY" },
        { "chain": "CHAIN_0XA86A", "pool": "euler-avax-re7labs-usdc", "protocol": "BEEFY" },
        { "chain": "CHAIN_0X89", "pool": "morpho-compound-usdc", "protocol": "BEEFY" },
        { "chain": "CHAIN_0X1", "pool": "0xBe53A109B494E5c9f97b9Cd39Fe969BE68BF6204", "protocol": "YEARN" },
        { "chain": "CHAIN_0XA4B1", "pool": "0x9FA306b1F4a6a83FEC98d8eBbaBEDfF78C407f6B", "protocol": "YEARN" },
        { "chain": "CHAIN_HYPERLIQUID_MAINNET", "pool": "0x5555555555555555555555555555555555555555", "protocol": "HYPERLEND" },
        { "chain": "CHAIN_HYPERLIQUID_MAINNET", "pool": "0xdfc24b077bc1425ad1dea75bcb6f8158e10df303", "protocol": "HYPERLIQUID" }
      ]
    }
  }'

```

### Response example

```json
{
  "data": {
    "getProtocolPoolDetails": [
      {
        "chain": "CHAIN_0X1",
        "protocol": "AAVE",
        "pool": "USDC",
        "apy": {
          "baseApy": "3.8303938852289443",
          "extraApy": "0",
          "totalApy": "3.8303938852289443"
        },
        "tvl": {
          "underlying": {
            "USDC": 1357781103.438384
          },
          "totals": {
            "USD": 1357523803.9192824
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_0XA",
        "protocol": "AAVE",
        "pool": "USDC",
        "apy": {
          "baseApy": "5.166383243309225",
          "extraApy": "0",
          "totalApy": "5.166383243309225"
        },
        "tvl": {
          "underlying": {
            "USDC": 3156316.703574
          },
          "totals": {
            "USD": 3155464.498064035
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X2105",
        "protocol": "AAVE",
        "pool": "USDC",
        "apy": {
          "baseApy": "5.80020569404005",
          "extraApy": "0",
          "totalApy": "5.80020569404005"
        },
        "tvl": {
          "underlying": {
            "USDC": 62640904.343778
          },
          "totals": {
            "USD": 62628037.27561674
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_0XA4B1",
        "protocol": "AAVE",
        "pool": "USDC",
        "apy": {
          "baseApy": "4.67350768519641",
          "extraApy": "0",
          "totalApy": "4.67350768519641"
        },
        "tvl": {
          "underlying": {
            "USDC": 48087578.40484
          },
          "totals": {
            "USD": 48073334.3832407
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X89",
        "protocol": "AAVE",
        "pool": "USDC",
        "apy": {
          "baseApy": "4.516823200809994",
          "extraApy": "0",
          "totalApy": "4.516823200809994"
        },
        "tvl": {
          "underlying": {
            "USDC": 11233523.231347
          },
          "totals": {
            "USD": 11230308.421668652
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_0XA86A",
        "protocol": "AAVE",
        "pool": "USDC",
        "apy": {
          "baseApy": "5.264611877572345",
          "extraApy": "0",
          "totalApy": "5.264611877572345"
        },
        "tvl": {
          "underlying": {
            "USDC": 22952694.159178
          },
          "totals": {
            "USD": 22945737.886159178
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X1",
        "protocol": "COMPOUNDV3",
        "pool": "0xc3d688B66703497DAA19211EEdff47f25384cdc3",
        "apy": {
          "baseApy": "5.21",
          "extraApy": "0.21051430171037105",
          "totalApy": "5.420514301710371"
        },
        "tvl": {
          "underlying": {
            "USDC": 527019612.332527,
            "COMP": 99999.98947746227,
            "WBTC": 5555.20800645,
            "WETH": 58237.826810963634,
            "UNI": 721564.861105352,
            "LINK": 539147.3514437095,
            "wstETH": 26387.486377722984,
            "cbBTC": 285.53342057,
            "tBTC": 223.10100172348598,
            "weETH": 1434.7340180049846,
            "deUSD": 7758073.146203467,
            "sdeUSD": 4999307.409103112,
            "rsETH": 9.499034626854561
          },
          "totals": {
            "USD": 1698509470.7874575
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_0XA",
        "protocol": "COMPOUNDV3",
        "pool": "0x2e44e174f7D53F0212823acC11C01A11d58c5bCB",
        "apy": {
          "baseApy": "3.99",
          "extraApy": "0.7574438092414267",
          "totalApy": "4.747443809241427"
        },
        "tvl": {
          "underlying": {
            "USDC": 5231183.324616,
            "OP": 411474.9402827211,
            "WETH": 379.0523800594593,
            "WBTC": 64.08336794,
            "wstETH": 490.38359530909185,
            "wUSDM": 0.3161045263861281
          },
          "totals": {
            "USD": 17538307.976268906
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X2105",
        "protocol": "COMPOUNDV3",
        "pool": "0xb125E6687d4313864e53df431d5425969c15Eb2F",
        "apy": {
          "baseApy": "3",
          "extraApy": "1.0614861100090107",
          "totalApy": "4.06148611000901"
        },
        "tvl": {
          "underlying": {
            "USDC": 19410619.105141,
            "cbETH": 1214.7166498220577,
            "WETH": 1815.6511346806894,
            "wstETH": 786.8015742029404,
            "cbBTC": 149.06599882,
            "tBTC": 2.483795325530281
          },
          "totals": {
            "USD": 55856658.50350156
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_0XA4B1",
        "protocol": "COMPOUNDV3",
        "pool": "0x9c4ec768c28520B50860ea7a15bd7213a9fF58bf",
        "apy": {
          "baseApy": "8.7",
          "extraApy": "1.0231524135486967",
          "totalApy": "9.723152413548696"
        },
        "tvl": {
          "underlying": {
            "USDC": 30981326.815902,
            "ARB": 6654010.918310293,
            "GMX": 4887.870079567332,
            "WETH": 3426.7651903553065,
            "WBTC": 281.02227313,
            "wstETH": 2896.714465041413,
            "ezETH": 133.579323061774,
            "wUSDM": 0.000002787452384547
          },
          "totals": {
            "USD": 99179311.9418147
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X89",
        "protocol": "COMPOUNDV3",
        "pool": "0xF25212E676D1F7F89Cd72fFEe66158f541246445",
        "apy": {
          "baseApy": "12.17",
          "extraApy": "0",
          "totalApy": "12.17"
        },
        "tvl": {
          "underlying": {
            "USDC": 6195836.642798,
            "WETH": 269.18856677208214,
            "WBTC": 108.4802625,
            "WPOL": 825923.7069480693,
            "MaticX": 413827.84072025266,
            "stMATIC": 387.24505938313365
          },
          "totals": {
            "USD": 20692140.739029147
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X38",
        "protocol": "BEEFY",
        "pool": "pancake-cow-bsc-usdc-wbnb-vault",
        "apy": {
          "baseApy": "13.379103080956867",
          "extraApy": "0",
          "totalApy": "13.379103080956867"
        },
        "tvl": {
          "underlying": {
            "USDC": 123113.97582259105,
            "WBNB": 9.492537443839165
          },
          "totals": {
            "cowPancakeUSDC-WBNB": 190.9922866978641,
            "USD": 132283.4251471276
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_0XA86A",
        "protocol": "BEEFY",
        "pool": "euler-avax-re7labs-usdc",
        "apy": {
          "baseApy": "5.788597580197186",
          "extraApy": "0",
          "totalApy": "5.788597580197186"
        },
        "tvl": {
          "underlying": {},
          "totals": {
            "USDC": 1409978.559545,
            "USD": 1409564.025848494
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X89",
        "protocol": "BEEFY",
        "pool": "morpho-compound-usdc",
        "apy": {
          "baseApy": "6.865942498805544",
          "extraApy": "0",
          "totalApy": "6.865942498805544"
        },
        "tvl": {
          "underlying": {},
          "totals": {
            "USDC": 707808.684848,
            "USD": 707600.5890946547
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_0X1",
        "protocol": "YEARN",
        "pool": "0xBe53A109B494E5c9f97b9Cd39Fe969BE68BF6204",
        "apy": {
          "baseApy": "6.110545906558906",
          "extraApy": "0",
          "totalApy": "6.110545906558906"
        },
        "tvl": {
          "underlying": {
            "USDC": 23241848.993009
          },
          "totals": {
            "USD": 23235015.889405057
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_0XA4B1",
        "protocol": "YEARN",
        "pool": "0x9FA306b1F4a6a83FEC98d8eBbaBEDfF78C407f6B",
        "apy": {
          "baseApy": "13.772237437561508",
          "extraApy": "0",
          "totalApy": "13.772237437561508"
        },
        "tvl": {
          "underlying": {
            "USDC": 193910.849301
          },
          "totals": {
            "USD": 193853.8395113055
          }
        },
        "error": null
      },
      {
        "chain": "CHAIN_HYPERLIQUID_MAINNET",
        "protocol": "HYPERLEND",
        "pool": "0x5555555555555555555555555555555555555555",
        "apy": {
          "baseApy": "0.4710024079875641",
          "extraApy": "0",
          "totalApy": "0.4710024079875641"
        },
        "tvl": null,
        "error": "TVL data for HYPERLEND on CHAIN_HYPERLIQUID_MAINNET for pool 0x5555555555555555555555555555555555555555 is not available. "
      },
      {
        "chain": "CHAIN_HYPERLIQUID_MAINNET",
        "protocol": "HYPERLIQUID",
        "pool": "0xdfc24b077bc1425ad1dea75bcb6f8158e10df303",
        "apy": {
          "baseApy": "7.536027001871402",
          "extraApy": "0",
          "totalApy": "7.536027001871402"
        },
        "tvl": {
          "underlying": {},
          "totals": {
            "USD": 429603300.369398
          }
        },
        "error": null
      }
    ]
  }
}
```

