---
sidebar_position: 13
title: 👀 Get API Usage Tracking
---

# 👀 Get API Usage Tracking

Retrieve detailed usage statistics for a specific API endpoint. This endpoint provides information about monthly limits, remaining quota, and consumption per API method, helping you monitor usage and prevent unexpected rate limit issues.

## 🔎 Get Endpoint Usage

```bash
curl -X GET "http://3.68.132.41:5001/api/tracking/endpoint/all-tokens-sol" \
  -H "x-api-key: YOUR_API_KEY_HERE"
```

## 🔁 Alternative Tracking Endpoints

You can track usage for specific API methods using the following endpoints:

```json
{
  "urls": [
    "/api/tracking/endpoint/status",
    "/api/tracking/endpoint/trump",
    "/api/tracking/endpoint/metrics",
    "/api/tracking/endpoint/loadbalancer",
    "/api/tracking/endpoint/endpoint",
    "/api/tracking/endpoint/trump",
    "/api/tracking/endpoint/balance",
    "/api/tracking/endpoint/parsed-transaction",
    "/api/tracking/endpoint/signature-status",
    "/api/tracking/endpoint/token-balance",
    "/api/tracking/endpoint/parsed-account-info",
    "/api/tracking/endpoint/signatures-for-address",
    "/api/tracking/endpoint/multiple-balances",
    "/api/tracking/endpoint/all-tokens-sol",
    "/api/tracking/endpoint/account-details",
    "/api/tracking/endpoint/record",
    "/api/tracking/endpoint/endpoints",
    "/api/tracking/endpoint/trends",
    "/api/tracking/endpoint/stats",
    "/api/tracking/endpoint/list"
  ]
}
```

## 📌 Response Example

```json
{
  "status": "success",
  "data": {
    "endpoint": "/event/all-tokens-sol",
    "usage": 58,
    "totalUsage": 3441,
    "limit": 200000000
  }
}
```

## 💁🏻‍♂️ Usage

Use this endpoint to monitor monthly request consumption for a specific API method and track remaining quota in real time. It enables granular usage visibility and better quota management per endpoint.
