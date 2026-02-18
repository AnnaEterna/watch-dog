---
sidebar_position: 29
title: 🎯 New Pools
---

# 🎯 Fetch New Pool

Retrieve the most recently created liquidity pool for a specific token address. The response includes pool ID, DEX, pool type, and timestamps, allowing you to track newly launched pools associated with a token. Currently supported DEXs: Raydium and Meteora.

## 🔎 Fetch New Pool

```bash
curl -X POST "http://3.68.132.41:5001/api/newpool" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "tokenAddress": "8oS1uCezxGqXLbJS5fQE7VojsMh5BRUbUgW94kNVPump"
  }'
```

## 📌 Response Example

```json
{
  "success": true,
  "data": {
    "pools": [
      {
        "_id": "682581f2ed219eb4584c7c84",
        "sPoolID": "6ZAeQSUtSQkQaH5GqRGqbSCwVnB9rX3kQgaC1RSYBUZk",
        "__v": 0,
        "dCreatedAt": "20XX-XX-XXTXX:XX:XX.XXXX",
        "dUpdatedAt": "20XX-XX-XXTXX:XX:XX.XXXX",
        "sDEX": "RAYDIUM",
        "sPoolType": "CLMM",
        "sRaydiumProgramType": "CLMM",
        "sTokenAddress": "8oS1uCezxGqXLbJS5fQE7VojsMh5BRUbUgW94kNVPump"
      }
    ],
    "count": 1,
    "filters": {
      "tokenAddress": "8oS1uCezxGqXLbJS5fQE7VojsMh5BRUbUgW94kNVPump",
      "dex": "ALL",
      "poolType": "ALL",
      "raydiumProgramType": "ALL"
    }
  }
}
```

## 💁🏻‍♂️ Usage

Use this endpoint to monitor newly created liquidity pools for a to
