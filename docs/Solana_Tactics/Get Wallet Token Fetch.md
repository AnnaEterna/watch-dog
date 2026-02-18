---
sidebar_position: 23
---

# 🤖 Get Wallet Token Fetch

#### Get Wallet Token Fetch

This API retrieves detailed token balance information for multiple wallet addresses and specified token mints in a single request. It allows you to query both wallet holdings and token-specific data, making it useful for tracking asset distribution across wallets. If no token address pass then it will return just SOL balance.

```sh
curl -X POST "http://3.68.132.41:5001/event/token-wallet-info" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "publicKeys": [
      "7oVru4LeRXnVvpBfYG3kYNMPoUBGR2bDgBhffuAajrVV",
      "H6HhXqvphyeWuFZGknNBm2cgcmqw4FLsfeZqhq5mg7Hb"
    ],
    "tokenMints": [
      "BGyjasmSzYM9hHiZ1LBU4EJ7KCtRjMSpbN4zTru3W5vf",
      "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
      "Dd8McpejH422yHGTqQj62TKW1azYjJWFfJwVrqgn6bb5"
    ]
  }'
```

#### 🧾 **Usage Example Without Token**

```sh
curl -X POST "http://3.68.132.41:5001/event/token-wallet-info" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "publicKeys": [
      "7oVru4LeRXnVvpBfYG3kYNMPoUBGR2bDgBhffuAajrVV",
      "H6HhXqvphyeWuFZGknNBm2cgcmqw4FLsfeZqhq5mg7Hb"
    ],
    "tokenMints": []
  }'
```

#### **📌 Response Example**

```json
{
  "status": "success",
  "data": {
    "results": [
      {
        "publicKey": "7oVru4LeRXnVvpBfYG3kYNMPoUBGR2bDgBhffuAajrVV",
        "solBalance": 0.189630971,
        "tokens": [
          {
            "tokenMint": "BGyjasmSzYM9hHiZ1LBU4EJ7KCtRjMSpbN4zTru3W5vf",
            "hasTokenAccount": true,
            "balance": {
              "amount": 0,
              "decimals": 9
            }
          },
          {
            "tokenMint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
            "hasTokenAccount": false,
            "balance": {
              "amount": 0,
              "decimals": 6
            }
          },
          {
            "tokenMint": "Dd8McpejH422yHGTqQj62TKW1azYjJWFfJwVrqgn6bb5",
            "hasTokenAccount": false,
            "balance": {
              "amount": 0,
              "decimals": 9
            }
          }
        ]
      },
      {
        "publicKey": "H6HhXqvphyeWuFZGknNBm2cgcmqw4FLsfeZqhq5mg7Hb",
        "solBalance": 0.095637223,
        "tokens": [
          {
            "tokenMint": "BGyjasmSzYM9hHiZ1LBU4EJ7KCtRjMSpbN4zTru3W5vf",
            "hasTokenAccount": true,
            "balance": {
              "amount": 6533296835789271,
              "decimals": 9
            }
          },
          {
            "tokenMint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
            "hasTokenAccount": true,
            "balance": {
              "amount": 30000702,
              "decimals": 6
            }
          },
          {
            "tokenMint": "Dd8McpejH422yHGTqQj62TKW1azYjJWFfJwVrqgn6bb5",
            "hasTokenAccount": true,
            "balance": {
              "amount": 311976000000000,
              "decimals": 9
            }
          }
        ]
      }
    ],
    "endpoint": "helius",
    "isRestriction": false,
    "responseTime": "83ms"
  }
}
```

#### 💁🏻‍♂️ Usage

Use this endpoint to retrieve detailed balance information for multiple wallets and selected token mints. It returns both SOL and SPL token balances.
