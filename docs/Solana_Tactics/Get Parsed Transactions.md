---
sidebar_position: 19
---

# 🔍 Get Parsed Transactions

#### Get Parsed Transactions

This API retrieves detailed, parsed information about a specific Solana transaction using its signature. It provides a complete breakdown of the transaction, including block time, fees, balances, token movements, log messages, and other metadata.

```sh
curl -X POST "http://3.68.132.41:5001/event/parsed-transaction" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "signature": "4w5Y79bfNjU9xAYGXQ7ke44mN9r6GxeHrpmd4DTUPBptg75hvquofhw2MRJb9cSkbaPAqc7e3uNdsVRSeiPDPvSu"
  }'
```

#### **📌 Response Example**

```json
{
  "status": "success",
  "data": {
    "transaction": {
      "blockTime": 1737458929,
      "meta": {
        "computeUnitsConsumed": 150,
        "err": null,
        "fee": 5000,
        "innerInstructions": [],
        "logMessages": [
          "Program 11111111111111111111111111111111 invoke [1]",
          "Program 11111111111111111111111111111111 success"
        ],
        "postBalances": [100233304, 1],
        "postTokenBalances": [],
        "preBalances": [100238304, 1],
        "preTokenBalances": [],
        "rewards": [],
        "status": {
          "Ok": null
        }
      },
      "slot": 315416464,
      "transaction": {
        "message": {
          "accountKeys": [
            {
              "pubkey": "7oVru4LeRXnVvpBfYG3kYNMPoUBGR2bDgBhffuAajrVV",
              "signer": true,
              "source": "transaction",
              "writable": true
            },
            {
              "pubkey": "11111111111111111111111111111111",
              "signer": false,
              "source": "transaction",
              "writable": false
            }
          ],
          "instructions": [
            {
              "parsed": {
                "info": {
                  "destination": "7oVru4LeRXnVvpBfYG3kYNMPoUBGR2bDgBhffuAajrVV",
                  "lamports": 100000,
                  "source": "7oVru4LeRXnVvpBfYG3kYNMPoUBGR2bDgBhffuAajrVV"
                },
                "type": "transfer"
              },
              "program": "system",
              "programId": "11111111111111111111111111111111",
              "stackHeight": null
            }
          ],
          "recentBlockhash": "FU6tuiowa22TMx7Yin65QVTMtz5vVFLQuoHw8MMcCN8"
        },
        "signatures": [
          "4w5Y79bfNjU9xAYGXQ7ke44mN9r6GxeHrpmd4DTUPBptg75hvquofhw2MRJb9cSkbaPAqc7e3uNdsVRSeiPDPvSu"
        ]
      },
      "version": "legacy"
    },
    "endpoint": "chainstack",
    "isRestriction": false,
    "responseTime": "78ms"
  }
}
```

#### 💁🏻‍♂️ Usage

Use this endpoint to analyze Solana transactions in detail using their signature. It's useful for debugging, auditing, and tracking the exact behavior and outcomes of transactions.
