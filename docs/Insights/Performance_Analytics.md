---
sidebar_position: 9
title: 📈 Performance Analytics
---

# 📈 Performance Analytics

Retrieve performance data for RPC providers over a selected timeframe. This endpoint analyzes latency, uptime, and errors, and returns comparative insights such as the fastest and slowest providers.

## 🔎 Get Performance Analysis

```bash
curl -X GET "http://3.68.132.41:5001/rpc/analytics/performance" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json"
```

## 📌 Response Example

```json
{
  "status": "success",
  "data": [
    {
      "_id": "helisustaked",
      "totalRequests": 1,
      "avgLatency": 1096,
      "minLatency": 1096,
      "maxLatency": 1096,
      "uptime": 1,
      "errors": 0,
      "p95Latency": 1096,
      "p99Latency": 1096
    },
    {
      "_id": "helius",
      "totalRequests": 4,
      "avgLatency": 1091.75,
      "minLatency": 985,
      "maxLatency": 1200,
      "uptime": 1,
      "errors": 0,
      "p95Latency": 1200,
      "p99Latency": 1200
    },
    {
      "_id": "quicknode",
      "totalRequests": 4,
      "avgLatency": 767.75,
      "minLatency": 695,
      "maxLatency": 958,
      "uptime": 1,
      "errors": 0,
      "p95Latency": 958,
      "p99Latency": 958
    },
    {
      "_id": "chainstack",
      "totalRequests": 4,
      "avgLatency": 424.75,
      "minLatency": 311,
      "maxLatency": 614,
      "uptime": 1,
      "errors": 0,
      "p95Latency": 614,
      "p99Latency": 614
    }
  ],
  "overallStats": {
    "totalRequests": 13,
    "avgLatencyAcrossProviders": 787.1538461538462,
    "fastestProvider": "chainstack",
    "slowestProvider": "helisustaked",
    "totalErrors": 0
  },
  "timeframe": "24h",
  "timestamp": "20XX-XX-XXTXX:XX:XX.XXXX"
}
```

## 💁🏻‍♂️ Usage

Use this endpoint to compare provider efficiency over time using latency percentiles (p95/p99), uptime, and error counts. It helps validate routing decisions, spot degradation early, and maintain high reliability with low response times.
