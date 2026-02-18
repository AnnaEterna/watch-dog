---
sidebar_position: 8
title: 🤡 Trump RPC
---

# 🤡 Trump RPC

Execute standard Solana RPC methods through WatchDog’s intelligent routing layer. This endpoint dynamically selects the best-performing RPC provider, executes your request, and returns both the RPC response and metadata about the endpoint used.

## 🔎 Execute RPC Request

```bash
curl -X POST "http://3.68.132.41:5001/rpc/trump" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "method": "getSlot",
    "params": [],
    "options": {
      "numberOfEndpoints": 2
    }
  }'
```

## 🧾 Usage Examples

```json
{
  "method": "sendTransaction",
  "params": [
    // Serialized transaction array from your wallet
  ]
}
```

```json
{
  "method": "getLatestBlockhash",
  "params": [],
  "options": {
    "numberOfEndpoints": 2
  }
}
```

```json
{
  "method": "getSlot",
  "params": [],
  "options": {
    "numberOfEndpoints": 2
  }
}
```

## 📌 Response Example

```json
{
  "status": "success",
  "data": {
    "name": "best-rpc-name",
    "endpoint": "https://best-rpc-url.com",
    "slot": 359959056,
    "latency": 68,
    "isRestriction": false
  }
}
```

## 💁🏻‍♂️ Usage

Use this endpoint to execute Solana RPC methods with built-in redundancy and optimized endpoint selection. It ensures high availability, automatic failover, and minimal latency by routing requests through the healthiest available providers.
