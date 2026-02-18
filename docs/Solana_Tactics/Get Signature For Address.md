---
sidebar_position: 26
---

# 📝 Get Signature For Address

#### Get Signature For Address

This API retrieves a list of recent transaction signatures for a given Solana address. It supports optional parameters to limit the number of results and to fetch signatures up to a specific transaction.

```sh
curl -X POST "http://3.68.132.41:5001/event/signatures-for-address" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "address": "25XDKjwcNjvYRhnzcwBoBCZ3sRFKr7ZKkVbY8zD7Jzk8",
    "limit": 10,
    "until": "AbqX5rKFvYXX9tF3y1a1Z8Bx1GS9wV6r1wFuFUDoX4SkMySfNcjenuBF789EmSxHBq62teNWvJyfUn9wmaxyzKb"
  }'
```

#### **📌 Response Example**

```json
{
  "status": "success",
  "data": {
    "signatures": [
      {
        "blockTime": 1741168787,
        "confirmationStatus": "confirmed",
        "err": null,
        "memo": null,
        "signature": "3cD838V1zLzpUjytZ8wKNsbUnCASVtULjYw7HQKM74dU6fwhSNpETkZBHmn2tuaGToE6RTd9EY9r68kh3LGbP6r",
        "slot": 324719938
      },
      {
        "blockTime": 1741161753,
        "confirmationStatus": "finalized",
        "err": null,
        "memo": null,
        "signature": "q9C8DzfsxdqRB7AnNT7Nd7izRjE1KTpnWjrpmFM3odmKFPfXMUtWvxoyTxBKoUkEtynUcgc6pqPzFZpr4Ft2jts",
        "slot": 324702223
      },
      {
        "blockTime": 1741141499,
        "confirmationStatus": "finalized",
        "err": null,
        "memo": null,
        "signature": "4JgAqDTBSNSoM34NWq88srcgXdFbWWYZG9Mho42LPNS43v3jHofvK7irgU2cmF1yywHsfRLSMoYM3dA4B2iK2Y3L",
        "slot": 324651188
      }
    ],
    "total": 3,
    "endpoint": "helisustaked",
    "isRestriction": false,
    "responseTime": "192ms"
  }
}
```

#### 💁🏻‍♂️ Usage

Use this endpoint to retrieve recent transactions associated with a specific wallet address on Solana, which is useful for transaction history, auditing, and syncing activity.
