---
sidebar_position: 27
---

# 🌪️ Get Token Pool Information

#### Get Token Pool Information

This API provides detailed insights into token liquidity pools for a given token mint address. It returns information such as total liquidity, number of pools, and token distribution across wallets. The request supports querying a specific token address and is ideal for monitoring asset flow and liquidity metrics in real-time. If no token address is provided, the endpoint defaults to showing general SOL balance information.

```sh
curl -X POST "http://3.68.132.41:5001/event/pool-info" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "tokenAddress": "BGyjasmSzYM9hHiZ1LBU4EJ7KCtRjMSpbN4zTru3W5vf"
  }'
```

#### **📌 Response Example**

```json
{
  "status": "success",
  "data": {
    "tokenAddress": "BGyjasmSzYM9hHiZ1LBU4EJ7KCtRjMSpbN4zTru3W5vf",
    "summary": {
      "totalPools": 1,
      "totalLiquidity": 486201.86,
      "totalVolume24h": 8350.26,
      "averagePrice": "0.2013",
      "dexBreakdown": {
        "RAYDIUM": 1
      },
      "poolTypeBreakdown": {
        "AMM": 1
      }
    },
    "pools": [
      {
        "poolId": "2UfT57k2oE13nbRxfQgAPrpygu287wvC2a8YDPs3JJU5",
        "pairAddress": "2UfT57k2oE13nbRxfQgAPrpygu287wvC2a8YDPs3JJU5",
        "tokenAddress": "BGyjasmSzYM9hHiZ1LBU4EJ7KCtRjMSpbN4zTru3W5vf",
        "poolType": "AMM",
        "dex": "RAYDIUM",
        "dexId": "raydium",
        "isFromDatabase": false,
        "source": "dexscreener",
        "baseToken": {
          "address": "BGyjasmSzYM9hHiZ1LBU4EJ7KCtRjMSpbN4zTru3W5vf",
          "name": "Orbitt Token",
          "symbol": "ORBT"
        },
        "quoteToken": {
          "address": "So11111111111111111111111111111111111111112",
          "name": "Wrapped SOL",
          "symbol": "SOL"
        },
        "url": "https://dexscreener.com/solana/2uft57k2oe13nbrxfqgaprpygu287wvc2a8ydps3jju5",
        "priceUsd": "0.2013",
        "priceNative": "0.001008",
        "marketCap": 3008738,
        "fdv": 4027792,
        "liquidity": {
          "usd": 486201.86,
          "base": 1208601,
          "quote": 1215.5126
        },
        "volume24h": 8350.26,
        "volume6h": null,
        "volume1h": null,
        "priceChange24h": -4.66,
        "priceChange6h": null,
        "priceChange1h": null,
        "txns24h": {
          "buys": 5,
          "sells": 7,
          "total": 12
        },
        "pairCreatedAt": "2024-03-27T22:05:56.000Z",
        "createdAt": "2024-03-27T22:05:56.000Z"
      }
    ],
    "metadata": {
      "timestamp": "2025-08-14T08:36:24.866Z",
      "totalPoolsFound": 1,
      "databasePools": 0,
      "dexScreenerPools": 1,
      "onChainVerified": 0,
      "supportedDEXs": [
        "RAYDIUM",
        "LAUNCHLAB",
        "METEORA",
        "PUMPSWAP",
        "PUMPFUN",
        "MOONIT"
      ],
      "supportedPoolTypes": [
        "AMM",
        "CPMM",
        "LAUNCHLAB",
        "METEORA",
        "DLMM",
        "STABLE",
        "DYN",
        "DYN2",
        "PUMPSWAP",
        "PUMPFUN",
        "MOONIT"
      ],
      "endpoint": "helius",
      "responseTime": "400ms",
      "cached": false,
      "network": "mainnet-only"
    }
  }
}
```

#### 💁🏻‍♂️ Usage

Use this endpoint to fetch all liquidity pools available on Solana DEXs for a given SPL token.\
It returns aggregated pool data including total liquidity, pool count, and token distribution insights.
