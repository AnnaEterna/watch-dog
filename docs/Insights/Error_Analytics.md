---
sidebar_position: 10
title: 🛑 Error Analytics
---

# 🛑 Error Analytics

Retrieve detailed error insights for RPC providers over a selected timeframe. This endpoint helps monitor error frequency, detect unstable providers, and maintain overall system reliability.

## 🔎 Get Error Analysis

```bash
curl -X GET "http://3.68.132.41:5001/rpc/analytics/errors" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json"
```

## 📌 Response Example

```json
{
  "status": "success",
  "data": [
    {
      "_id": "chainstack",
      "errorCount": 1,
      "errors": []
    },
    {
      "_id": "quicknode",
      "errorCount": 1,
      "errors": []
    }
  ],
  "timeframe": "24h",
  "timestamp": "20XX-XX-XXTXX:XX:XX.XXXX"
}
```

## 💁🏻‍♂️ Usage

Use this endpoint to analyze RPC provider stability by reviewing error counts over a defined timeframe. It enables early detection of unreliable endpoints, supports proactive failover strategies, and helps maintain high availability with minimal request failures.
