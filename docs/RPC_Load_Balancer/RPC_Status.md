---
sidebar_position: 4
title: 📡 RPC Status
---

# 📡 RPC Status

Fetch the real-time status of your monitored RPC endpoints. This endpoint provides visibility into health, latency, load balancer metrics, slot synchronization, and restriction status.

## 🔎 Fetching RPC Status

```bash
curl -X GET "http://3.68.132.41:5001/rpc/status" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json"
```

## 📌 Response Example

```json
{
  "status": "success",
  "data": {
    "metrics": {
      "active": 2,
      "total": 4,
      "endpoints": [
        {
          "name": "helius",
          "latency": 28,
          "status": "healthy",
          "isRestriction": false,
          "details": {
            "slot": 334885239,
            "healthScore": 1
          }
        },
        {
          "name": "quicknode",
          "latency": 260,
          "status": "healthy",
          "isRestriction": false,
          "details": {
            "slot": 334885238,
            "healthScore": 1
          }
        },
        {
          "name": "heliusstaked",
          "latency": -1,
          "status": "skipped",
          "isRestriction": true,
          "message": "Check skipped - non-restricted endpoints are healthy"
        }
      ],
      "nonRestrictedHealthy": 2,
      "restrictedHealthy": 0
    },
    "loadBalancer": {
      "helius": {
        "healthScore": 1,
        "currentLoad": 0,
        "totalRequests": 263,
        "failedRequests": 0,
        "status": "healthy",
        "latency": 28,
        "lastUpdated": "20XX-XX-XXTXX:XX:XX.XXXX",
        "geoScore": 0,
        "isRestriction": false
      },
      "quicknode": {
        "healthScore": 1,
        "currentLoad": 0,
        "totalRequests": 263,
        "failedRequests": 0,
        "status": "healthy",
        "latency": 260,
        "lastUpdated": "20XX-XX-XXTXX:XX:XX.XXXX",
        "geoScore": 0,
        "isRestriction": false
      },
      "heliusstaked": {
        "healthScore": 1,
        "currentLoad": 0,
        "totalRequests": 102,
        "failedRequests": 0,
        "status": "healthy",
        "latency": 37,
        "lastUpdated": "20XX-XX-XXTXX:XX:XX.XXXX",
        "geoScore": 0,
        "isRestriction": true
      },
      "chainstack": {
        "healthScore": 1,
        "currentLoad": 0,
        "totalRequests": 0,
        "failedRequests": 0,
        "status": "initialized",
        "latency": 0,
        "lastUpdated": "20XX-XX-XXTXX:XX:XX.XXXX",
        "geoScore": 0,
        "isRestriction": false
      }
    },
    "timestamp": "20XX-XX-XXTXX:XX:XX.XXXX"
  }
}
```

## 💁🏻‍♂️ Usage

Use this endpoint to monitor RPC health in real time, detect high-latency providers, identify restricted or skipped endpoints, track slot synchronization, and analyze load balancer performance.
