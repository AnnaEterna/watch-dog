---
sidebar_position: 24
---

# 💳 Get Parsed Account

#### Get Parsed Account

This API retrieves and parses detailed information about a specific Solana account. It provides insights such as balance (lamports), ownership, rent epoch, space usage, and account data type.

```sh
curl -X POST "http://3.68.132.41:5001/event/parsed-account-info" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "account": "8xPMKe1kq6PUZunJW3xrVD4tmo3t1mqTLFaYyZaaT34f"
  }'
```

#### **📌 Response Example**

```json
{
  "status": "success",
  "data": {
    "parsedInfo": {
      "data": {
        "type": "Buffer",
        "data": [247, 237, 227, 245, 215, 195, 222, 70, 179, 33, 63, 0, 0]
      },
      "executable": false,
      "lamports": 5324400,
      "owner": "CPMMoo8L3F4NbTegBCKVNunggL7H1ZpdTHKxQB5qKP1C",
      "rentEpoch": 18446744073709552000,
      "space": 637
    },
    "context": {
      "slot": 349113936
    },
    "endpoint": "helius",
    "isRestriction": false,
    "responseTime": "68ms"
  }
}
```

#### 💁🏻‍♂️ Usage

Use this endpoint to get full parsed information about any Solana account, including balance, ownership, and data type. This is useful for auditing accounts, checking statuses, or building monitoring tools.
