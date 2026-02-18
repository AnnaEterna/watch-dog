---
sidebar_position: 6
title: ⚖️ LoadBalancer Info
---

# ⚖️ LoadBalancer Info

Retrieve real-time performance and health data for RPC endpoints managed by the WatchDog load balancer. This endpoint provides visibility into health scores, request distribution, failure rates, latency, and routing conditions.

## 🔎 Get RPC LoadBalancer Info

```bash
curl -X GET "http://3.68.132.41:5001/rpc/loadbalancer" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json"
```

## 📌 Response Example

```json
{
  "status": "success",
  "data": {
    "helius": {
      "healthScore": 1,
      "currentLoad": 0,
      "totalRequests": 706,
      "failedRequests": 0,
      "status": "healthy",
      "latency": 399,
      "lastUpdated": "20XX-XX-XXTXX:XX:XX.XXXX",
      "geoScore": 0,
      "isRestriction": false
    },
    "quicknode": {
      "healthScore": 1,
      "currentLoad": 0,
      "totalRequests": 706,
      "failedRequests": 0,
      "status": "healthy",
      "latency": 258,
      "lastUpdated": "20XX-XX-XXTXX:XX:XX.XXXX",
      "geoScore": 0,
      "isRestriction": false
    },
    "chainstack": {
      "healthScore": 1,
      "currentLoad": 0,
      "totalRequests": 706,
      "failedRequests": 0,
      "status": "healthy",
      "latency": 131,
      "lastUpdated": "20XX-XX-XXTXX:XX:XX.XXXX",
      "geoScore": 0,
      "isRestriction": false
    },
    "heliusstaked": {
      "healthScore": 1,
      "currentLoad": 0,
      "totalRequests": 4,
      "failedRequests": 0,
      "status": "healthy",
      "latency": 79,
      "lastUpdated": "20XX-XX-XXTXX:XX:XX.XXXX",
      "geoScore": 0,
      "isRestriction": true
    }
  },
  "timestamp": "20XX-XX-XXTXX:XX:XX.XXXX"
}
```

## 💁🏻‍♂️ Usage

Use this endpoint to monitor live RPC node performance under the load balancer, detect overloaded or unhealthy providers, and optimize routing decisions based on real-time health, load, and latency metrics.
