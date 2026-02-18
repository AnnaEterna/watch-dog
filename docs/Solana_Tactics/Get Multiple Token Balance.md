---
sidebar_position: 22
---

# 🏷 Get Multiple Token Balance

#### Get Multiple Token Balance

This API retrieves the SOL balance and all associated SPL token balances for multiple public keys in a single request. It provides a full breakdown of each wallet’s SOL holdings and token assets, including amounts and decimals.

```sh
curl -X POST "http://3.68.132.41:5001/event/all-tokens-sol" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "publicKey": [
      "7oVru4LeRXnVvpBfYG3kYNMPoUBGR2bDgBhffuAajrVV",
      "H6HhXqvphyeWuFZGknNBm2cgcmqw4FLsfeZqhq5mg7Hb"
    ]
  }'
```

#### **📌 Response Example**

```json
{
  "status": "success",
  "data": {
    "balances": [
      {
        "publicKey": "7oVru4LeRXnVvpBfYG3kYNMPoUBGR2bDgBhffuAajrVV",
        "SOLbalance": 86114748,
        "tokenCount": 3,
        "tokens": [
          {
            "mint": "So11111111111111111111111111111111111111112",
            "amount": "0.009999996",
            "decimals": 9
          },
          {
            "mint": "BGyjasmSzYM9hHiZ1LBU4EJ7KCtRjMSpbN4zTru3W5vf",
            "amount": "200.122993419",
            "decimals": 9
          },
          {
            "mint": "GvmTPPD7M38kpkncdEr3K25fk64TDYWHuLjKU2WXVoci",
            "amount": "1",
            "decimals": 9
          }
        ]
      },
      {
        "publicKey": "H6HhXqvphyeWuFZGknNBm2cgcmqw4FLsfeZqhq5mg7Hb",
        "SOLbalance": 95637223,
        "tokenCount": 4,
        "tokens": [
          {
            "mint": "BGyjasmSzYM9hHiZ1LBU4EJ7KCtRjMSpbN4zTru3W5vf",
            "amount": "6533296.835789271",
            "decimals": 9
          },
          {
            "mint": "GvmTPPD7M38kpkncdEr3K25fk64TDYWHuLjKU2WXVoci",
            "amount": "1",
            "decimals": 9
          },
          {
            "mint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
            "amount": "30.000702",
            "decimals": 6
          },
          {
            "mint": "Dd8McpejH422yHGTqQj62TKW1azYjJWFfJwVrqgn6bb5",
            "amount": "311976",
            "decimals": 9
          }
        ]
      }
    ],
    "endpoint": "helius",
    "isRestriction": false,
    "responseTime": "146ms"
  }
}
```

#### 💁🏻‍♂️ Usage

Use this endpoint to retrieve complete balance data (both SOL and tokens) for multiple wallets efficiently, ideal for portfolio tracking, auditing, or wallet management.
