---
sidebar_position: 30
title: ♟️ New Pools By Dex
---

# ♟️ Fetch New Pool By Dex

This endpoint retrieves the most recently created liquidity pools for a specified DEX and pool type. It returns details such as pool ID, DEX, pool type, and timestamps. Currently supported DEXs: Raydium and Meteora.

## 🔎 Fetch New Pool By Dex

```bash
curl -X POST "http://3.68.132.41:5001/api/newpool/dex" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "dex": "RAYDIUM",
    "poolType": "CLMM",
    "limit": 50
}'
```

## 🧾 Usage Examples

```json
{
  "dex": "METEORA",
  "poolType": "DYN",
  "limit": 50
}
```

```json
{
  "dex": "RAYDIUM",
  "poolType": "CLMM",
  "limit": 50
}
```

## 📌 Response Example

```json
{
  "success": true,
  "data": {
    "pools": [
      {
        "_id": "682587e7ed219eb4584c7ca3",
        "sPoolID": "Ckfe9TJkiTUPvTpChZjDi1DiHWoNLH9vWgMXvX9ziHW",
        "__v": 0,
        "dCreatedAt": "20XX-XX-XXTXX:XX:XX.XXXX",
        "dUpdatedAt": "20XX-XX-XXTXX:XX:XX.XXXX",
        "sDEX": "RAYDIUM",
        "sPoolType": "CLMM",
        "sRaydiumProgramType": "CLMM",
        "sTokenAddress": "5CaXwoKi7FMe64axfd3taeq7dBrzrr7f4aoaN2fTW4gM"
      }
    ],
    "count": 4,
    "filters": {
      "dex": "RAYDIUM",
      "poolType": "CLMM",
      "raydiumProgramType": "ALL",
      "limit": 50
    }
  }
}
```

## 💁🏻‍♂️ Usage

Use this endpoint to retrieve newly created liquidity pools filtered by DEX and pool type.
