---
sidebar_position: 2
title: 🧨 Ignite
---

# 🧨 Ignite

In a constantly shifting network environment, **WatchDog** continuously monitors multiple RPC providers, evaluates their health, tracks real-time performance, and intelligently routes traffic to the most optimal endpoint.

Built for performance-critical Web3 infrastructure.

## ✅ Requirements

Before getting started, make sure your environment meets the following:

- **Node.js 20+**
- **API Key** — required for authentication (generate it via the dashboard)

## 👀 Prerequisites

To interact with WatchDog, ensure your API requests follow these requirements:

- Use **TLS 1.2+**
- Include a valid **API key**
- Send requests to the correct base URL

## 🔗 API Base URL

All API requests should be directed to:

```bash
http://3.68.132.41:5001
```

## 🔑 Authentication

All requests must include your API key in the `x-api-key` header.

### Example

```bash
curl -X GET "http://3.68.132.41:5001/api/keys/list" \
  -H "x-api-key: YOUR_API_KEY"
```

If the key is valid, the API will return your associated resources.

## ⚠️ Security Best Practices

Protect your infrastructure.

- 🔒 Keep API keys confidential
- 🔒 Store API keys in environment variables
- 🔒 Implement rate limiting on your side
- 🔒 RPC URLs are never logged or stored

Security is built into WatchDog’s architecture — but operational discipline is your responsibility.
