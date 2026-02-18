---
sidebar_position: 20
---

# 🪧 Get Signature Status

#### Get Signature Status

This API checks the status of a specific Solana transaction using its signature. It provides details about the confirmation status, slot, errors (if any), and overall result of the transaction.

```sh
curl -X POST "http://3.68.132.41:5001/event/signature-status" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "signature": "5kFeUy6JrF5nWFW825VnadCZbtCbY4vfnY5PWujwsws2Ky1gxjesDUcSyDPYtZScczmc5RS5u3yAJCZrDTUVP2QQ"
  }'
```

#### **📌 Response Example**

```json
{
  "status": "success",
  "data": {
    "status": {
      "confirmationStatus": "finalized",
      "confirmations": null,
      "err": null,
      "slot": 350402258,
      "status": {
        "Ok": null
      }
    },
    "endpoint": "quicknode",
    "isRestriction": false,
    "responseTime": "97ms"
  }
}
```

#### 💁🏻‍♂️ Usage

Use this endpoint to verify whether a transaction has been successfully confirmed, its current state, and any errors associated with it by providing the transaction signature.
