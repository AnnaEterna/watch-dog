---
sidebar_position: 18
title: 🏦 Multiple SOL Balances
---

# 🏦 Get Multiple SOL Balances

Retrieve the SOL balances of multiple wallet addresses in a single request. This endpoint is optimized for batch balance checks, reducing overhead and improving efficiency when monitoring multiple accounts.

## 🔎 Get Multiple SOL Balances

```bash
curl -X POST "http://3.68.132.41:5001/event/multiple-balances" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "publicKey": [
      "7oVru4LeRXnVvpBfYG3kYNMPoUBGR2bDgBhffuAajrVV",
      "H6HhXqvphyeWuFZGknNBm2cgcmqw4FLsfeZqhq5mg7Hb",
      "81GFX4rEWJUb5eqXFjgUDeGtVHPAAjDhPK7QE6hzceQJ"
    ]
  }'
```

## 📌 Response Example

```json
{
  "status": "success",
  "data": {
    "balances": [
      {
        "publicKey": "7oVru4LeRXnVvpBfYG3kYNMPoUBGR2bDgBhffuAajrVV",
        "SOLbalance": 86114748
      },
      {
        "publicKey": "H6HhXqvphyeWuFZGknNBm2cgcmqw4FLsfeZqhq5mg7Hb",
        "SOLbalance": 95637223
      },
      {
        "publicKey": "81GFX4rEWJUb5eqXFjgUDeGtVHPAAjDhPK7QE6hzceQJ",
        "SOLbalance": 2191996
      }
    ],
    "endpoint": "helius",
    "isRestriction": false,
    "responseTime": "28ms"
  }
}
```

## 💁🏻‍♂️ Usage

Use this endpoint to batch query SOL balances for multiple wallet addresses in a single call. It improves performance and reduces network overhead when tracking multiple accounts simultaneously.
