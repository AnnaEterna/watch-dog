---
sidebar_position: 15
title: 🌟 Get API Trends
---

# 🌟 Get API Trends

Retrieve time-series data to analyze usage patterns and performance trends of your RPC endpoints over a selected period. This endpoint helps you monitor how endpoint health, traffic, and latency evolve over time, making it ideal for visualizations and long-term trend analysis.

## 🔎 Get API Trends

```bash
curl -X GET "http://3.68.132.41:5001/api/usage/endpoints" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json"
```

## 📌 Response Example

```json
{
  "status": "success",
  "endpoints": [
    {
      "endpointName": "helius",
      "status": "healthy",
      "requestCount": 15,
      "avgLatency": 983,
      "minLatency": 835,
      "maxLatency": 1200,
      "successRate": 100,
      "errorCount": 0,
      "apiKeyCount": 1,
      "solanaCore": "2.1.9",
      "featureSet": 3039680930
    },
    {
      "endpointName": "chainstack",
      "status": "healthy",
      "requestCount": 14,
      "avgLatency": 421,
      "minLatency": 266,
      "maxLatency": 834,
      "successRate": 100,
      "errorCount": 0,
      "apiKeyCount": 1,
      "solanaCore": "2.1.13",
      "featureSet": 1725507508
    }
  ],
  "timeFrame": {
    "type": "month",
    "startDate": "20XX-XX-XXTXX:XX:XX.XXXX",
    "endDate": "20XX-XX-XXTXX:XX:XX.XXXX"
  },
  "summary": {
    "totalEndpoints": 6,
    "totalRequests": 52,
    "healthyEndpoints": 4,
    "unhealthyEndpoints": 2,
    "avgLatency": 684,
    "minLatency": 266,
    "maxLatency": 1200
  }
}
```

## 💁🏻‍♂️ Usage

Use this endpoint to track and visualize historical RPC performance, identify trends, monitor success rates, and detect anomalies over time. Combine timeframe filters and grouping logic (hourly, daily, weekly, monthly) to gain deeper operational insights and optimize routing strategies.
