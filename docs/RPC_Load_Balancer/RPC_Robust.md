---
sidebar_position: 7
title: 🏆 RPC Robust
---

# 🏆 RPC Robust

Retrieve the healthiest available RPC endpoint based on real-time performance and optional regional filtering. WatchDog evaluates latency, health score, and geographical score to return the best-performing endpoint for optimal routing.

## 🔎 Get Healthy RPC

```bash
curl -X POST "http://3.68.132.41:5001/rpc/endpoint" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{"rpcMethod": "getConfirmedTransaction"}'
```

### 🌍 Optional Region Filter

You can filter endpoints by geographical relevance using the `region` query parameter.

```bash
/rpc/endpoint?region=PL
/rpc/endpoint?region=IN
```

Example region codes:

- `PL` – Poland
- `IN` – India

## 📌 Valid rpcMethod Values

The following `rpcMethod` values can be passed in the request body:

```json
[
  "getBalance",
  "getAccountInfo",
  "getMultipleAccounts",
  "getMinimumBalanceForRentExemption",
  "getBlock",
  "getBlocks",
  "getBlockHeight",
  "getBlockTime",
  "getFirstAvailableBlock",
  "getLatestBlockhash",
  "getTransaction",
  "getTransactions",
  "sendTransaction",
  "simulateTransaction",
  "getFeeForMessage",
  "getSignatureStatuses",
  "getSignaturesForAddress",
  "getEpochInfo",
  "getEpochSchedule",
  "getSlot",
  "getSlotLeader",
  "getSlotLeaders",
  "getLogs",
  "getConfirmedSignaturesForAddress2",
  "getConfirmedTransaction",
  "getTokenAccountsByOwner",
  "getTokenLargestAccounts",
  "getTokenSupply",
  "getVoteAccounts",
  "getInflationRate",
  "getInflationReward",
  "getInflationGovernor",
  "getProgramAccounts",
  "getParsedAccountInfo",
  "getParsedProgramAccounts",
  "getClusterNodes",
  "getHealth",
  "getGenesisHash",
  "getLeaderSchedule",
  "isBlockhashValid",
  "getConfirmedBlock",
  "getRecentBlockhash"
]
```

## 📌 Response Example

```json
{
  "status": "success",
  "data": {
    "name": "best-rpc-name",
    "endpoint": "https://best-rpc-url.com",
    "latency": 94,
    "healthScore": 0.95,
    "geoScore": 0.85,
    "isRestriction": false,
    "responseTime": "13ms"
  }
}
```

## 💁🏻‍♂️ Usage

Use this endpoint to dynamically retrieve the healthiest RPC endpoint for a specific region, ensuring high availability, low latency, and optimal RPC performance tailored to user location and request type.
