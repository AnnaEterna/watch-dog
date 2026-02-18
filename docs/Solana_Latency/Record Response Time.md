---
sidebar_position: 28
title: 📏 Record Response Time
---

# 📏 Record Response Time

Record response times for specific RPC methods across different RPC endpoints. This endpoint is used to track performance and latency of RPC calls, helping detect slow responses and optimize routing strategies.

## 🔎 Record Method Response Time

```bash
curl -X POST "http://3.68.132.41:5001/api/throttle/record" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "endpointName": "helius",
    "responseTime": 4500,
    "method": "getAccountInfo"
  }'
```

## 🧾 Request Body Examples

```json
{
  "endpointName": "helius",
  "responseTime": 4500,
  "method": "getAccountInfo"
}
```

```json
{
  "endpointName": "QUICKNODE",
  "responseTime": 4500,
  "method": "getSlot"
}
```

```json
{
  "endpointName": "CHAINSTACK",
  "responseTime": 4500,
  "method": "getLatestBlockhash"
}
```

```json
{
  "endpointName": "HELIUSSTAKED",
  "responseTime": 4500,
  "method": "sendTransaction"
}
```

## 📌 Response Example

```json
{
  "success": true
}
```

## 💁🏻‍♂️ Usage

Use this endpoint to log high response times for specific RPC methods and endpoints. It enables detection of slow-performing nodes and supports throttling, alerting, and infrastructure optimization workflows.

## 🧹 AUTO Clean Recorded Response Time (Last 10 min)

Recorded response time entries are automatically cleaned every 10 minutes. This ensures that performance tracking remains focused on recent data and prevents stale metrics from influencing routing or throttling decisions.
