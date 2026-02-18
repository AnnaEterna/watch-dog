---
sidebar_position: 11
title: 👣 Get API Metrics
---

# 👣 Get API Metrics

Retrieve comprehensive usage statistics for your RPC endpoints with flexible filtering and pagination. This endpoint provides aggregated analytics across all endpoints or filtered by specific criteria such as timeframe or provider name.

## 🔎 Get API Usage Statistics

```bash
curl -X GET "http://3.68.132.41:5001/api/usage/stats" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json"
```

### 🔍 Filtered Query Examples

```bash
/api/usage/stats?timeFrame=day&page=1&limit=20&endpointName=HELIUS
/api/usage/stats?timeFrame=day&page=1&limit=20&endpointName=QUICKNODE
```

## 📌 Response Example

```json
{
  "status": "success",
  "results": [
    {
      "endpointName": "helius",
      "status": "healthy",
      "requestCount": 15,
      "avgLatency": 983,
      "minLatency": 835,
      "maxLatency": 1200,
      "successRate": 100,
      "successCount": 15,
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
      "successCount": 14,
      "errorCount": 0,
      "apiKeyCount": 1,
      "solanaCore": "2.1.13",
      "featureSet": 1725507508
    }
  ],
  "totalCount": 6,
  "summary": {
    "totalRequests": 52,
    "uniqueEndpointCount": 4,
    "uniqueApiKeyCount": 1,
    "healthyEndpoints": 4,
    "unhealthyEndpoints": 2,
    "avgLatency": 684
  },
  "statusBreakdown": [
    {
      "_id": "healthy",
      "count": 4,
      "totalRequests": 50
    },
    {
      "_id": "unhealthy",
      "count": 2,
      "totalRequests": 2
    }
  ],
  "activityBreakdown": [
    {
      "_id": true,
      "count": 6,
      "totalRequests": 52
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "totalPages": 1
  },
  "timeFrame": {
    "type": "day",
    "startDate": "20XX-XX-XXTXX:XX:XX.XXXX",
    "endDate": "20XX-XX-XXTXX:XX:XX.XXXX"
  }
}
```

## 💁🏻‍♂️ Usage

Use this endpoint to track API key usage, monitor RPC performance, and analyze request metrics across providers. Apply filters such as `timeFrame`, `endpointName`, and pagination parameters to retrieve precise usage insights and optimize routing strategies.
