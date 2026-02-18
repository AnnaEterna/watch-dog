---
sidebar_position: 21
---

# 🎫 Get Token Balance

#### Get Token Balance

This API retrieves the token balance of a specific Solana token account. It returns the raw amount, decimals, and formatted UI values, along with endpoint and response time information.

```sh
curl -X POST "http://3.68.132.41:5001/event/token-balance" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "account": "hpyL8kR2PEx5VmCa4Ko4LBJTx94hPdFDsWNV2Vw3ELF"
  }'
```

#### **📌 Response Example**

```json
{
  "status": "success",
  "data": {
    "balance": {
      "amount": "803167261553",
      "decimals": 9,
      "uiAmount": 803.167261553,
      "uiAmountString": "803.167261553"
    }
  },
  "endpoint": "helisustaked",
  "isRestriction": false,
  "responseTime": "150ms"
}
```

#### 💁🏻‍♂️ Usage

Use this endpoint to check the balance of any specific Solana token account with precise decimal handling for token values.
