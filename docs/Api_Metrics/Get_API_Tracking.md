---
sidebar_position: 12
title: 💡 Get API Tracking
---

# 💡 Get API Tracking

Retrieve detailed information about your current API usage, including total monthly limits, remaining quota, reset timestamps, and per-endpoint consumption breakdown. This endpoint is essential for monitoring usage and preventing unexpected rate limit issues.

## 🔎 Get API Detailed Tracking

```bash
curl -X GET "http://3.68.132.41:5001/api/tracking/consumption" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json"
```

## 📌 Response Example

```json
{
  "status": "success",
  "data": {
    "currentUsage": 3415,
    "limit": 200000000,
    "planType": "Overwatch",
    "usageByEndpoint": {
      "/event/balance": 2664,
      "/event/account-details": 44,
      "/event/parsed-account-info": 112,
      "/event/parsed-transaction": 34,
      "/event/signature-status": 37,
      "/event/token-balance": 92,
      "/rpc/trump": 34,
      "/rpc/endpoint": 27,
      "/api/keys/list": 25,
      "/rpc/status": 35,
      "/api/throttle/record": 49,
      "/rpc/metrics": 25,
      "/rpc/loadbalancer": 25,
      "/rpc/analytics/performance": 50,
      "/rpc/analytics/errors": 25,
      "/event/multiple-balances": 26,
      "/event/parsed-transaction/": 1,
      "/event/all-tokens-sol": 58,
      "/event/signatures-for-address": 26,
      "/api/newpool": 25,
      "/event/all-tokens-sol/event/all-tokens-sol": 1
    },
    "history": [],
    "lastReset": "20XX-XX-XXTXX:XX:XX.XXXX",
    "percentUsed": 0
  }
}
```

## 💁🏻‍♂️ Usage

Use this endpoint to monitor monthly request consumption, remaining quota, and reset timing in real time. It enables proactive quota management, usage optimization, and better planning for scaling or upgrading your subscription plan.
