---
sidebar_position: 17
---

# 💵 Get SOL Balance

#### Get SOL Balance

This API retrieves the SOL token balance of a given Solana wallet address by providing the public key. It returns the balance along with the endpoint used and the response time.

```sh
curl -X POST "http://3.68.132.41:5001/event/balance" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "publicKey": "7oVru4LeRXnVvpBfYG3kYNMPoUBGR2bDgBhffuAajrVV"
  }'
```

#### **📌 Response Example**

```json
{
  "status": "success",
  "data": {
    "balance": 2039280,
    "endpoint": "quicknode",
    "isRestriction": false,
    "responseTime": "46ms"
  }
}
```

#### 💁🏻‍♂️ Usage

Use this endpoint to check the SOL balance of any wallet address on the Solana network, ensuring quick and accurate balance retrieval with low response times.
