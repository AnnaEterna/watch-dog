---
sidebar_position: 25
---

# 🎒Get Account Details

#### Get Account Details

This API fetches the raw details of a specific Solana account. It provides unparsed binary data, balance information (lamports), ownership, rent epoch, space, and executable status.

```sh
curl -X POST "http://3.68.132.41:5001/event/account-details" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "account": "TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb"
  }'
```

#### **📌 Response Example**

```json
{
  "status": "success",
  "data": {
    "data": {
      "type": "Buffer",
      "data": [
        2, 0, 0, 0, 190, 51, 145, 195, 15, 69, 134, 171, 198, 7, 157, 157, 157,
        235, 231, 78, 23, 201, 236, 115, 99, 242, 110, 99, 253, 155, 110, 169,
        190, 110, 86, 51
      ]
    },
    "executable": true,
    "lamports": 1141440,
    "owner": "BPFLoaderUpgradeab1e11111111111111111111111",
    "rentEpoch": 18446744073709552000,
    "space": 36
  },
  "endpoint": "chainstack",
  "isRestriction": false,
  "responseTime": "76ms"
}
```

#### 💁🏻‍♂️ Usage

Use this endpoint to obtain low-level, raw details of any Solana account for development, debugging, or system audits.
