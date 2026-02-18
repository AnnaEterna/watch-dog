---
sidebar_position: 5
title: 📊 RPC Metrics
---

# 📊 RPC Metrics

Retrieve aggregated health metrics for your monitored RPC endpoints. This endpoint provides statistical performance data including average latency, maximum latency, minimum latency, and uptime status for each provider.

## 🔎 Get RPC Health Metrics

```bash
curl -X GET "http://3.68.132.41:5001/rpc/metrics" \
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
      "avgLatency": 94,
      "maxLatency": 151,
      "minLatency": 63,
      "uptime": 1
    },
    {
      "_id": "quicknode",
      "avgLatency": 218.777,
      "maxLatency": 264,
      "minLatency": 84,
      "uptime": 1
    },
    {
      "_id": "heliusstaked",
      "avgLatency": 68,
      "maxLatency": 68,
      "minLatency": 68,
      "uptime": 1
    },
    {
      "_id": "helius",
      "avgLatency": 287.777,
      "maxLatency": 640,
      "minLatency": 37,
      "uptime": 1
    }
  ],
  "timestamp": "20XX-XX-XXTXX:XX:XX.XXXX"
}
```

## 💁🏻‍♂️ Usage

Use this endpoint to monitor and compare RPC performance over time, identify the fastest providers, detect instability, and optimize your load balancing strategy based on real latency statistics.
