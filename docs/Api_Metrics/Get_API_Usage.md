---
sidebar_position: 14
title: 🌀 Get API Usage Trends
---

# 🌀 Get API Usage

Retrieve endpoint-level performance statistics and historical usage trends for RPC providers. This endpoint provides detailed metrics per RPC endpoint, allowing you to monitor health, latency, and request performance over time.

## 🔎 Get API Usage Trends

```bash
curl -X GET "http://3.68.132.41:5001/api/usage/trends" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json"
```

## 🔁 Filtered Query Example

```bash
/api/usage/trends?timeFrame=week&groupBy=day
```

## 📌 Response Example

```json
{
  "status": "success",
  "data": [
    {
      "timePeriod": "20XX-XX-XX",
      "endpointName": "chainstack",
      "requestCount": 9,
      "avgLatency": 392,
      "successCount": 9,
      "errorCount": 0,
      "successRate": 100,
      "statuses": ["healthy"]
    },
    {
      "timePeriod": "20XX-XX-XX",
      "endpointName": "quicknode",
      "requestCount": 5,
      "avgLatency": 753,
      "successCount": 4,
      "errorCount": 1,
      "successRate": 80,
      "statuses": ["unhealthy", "healthy"]
    }
  ],
  "count": 12,
  "timeFrame": {
    "type": "week",
    "groupBy": "day",
    "startDate": "20XX-XX-XXTXX:XX:XX.XXXX",
    "endDate": "20XX-XX-XXTXX:XX:XX.XXXX"
  }
}
```

## 💁🏻‍♂️ Usage

Use this endpoint to analyze historical usage patterns and RPC performance trends. Apply filters such as `timeFrame` and `groupBy` to evaluate daily or weekly endpoint behavior, detect instability, and optimize routing strategies based on long-term performance data.
