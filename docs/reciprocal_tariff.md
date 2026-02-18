---
sidebar_position: 3
title: 💰 Reciprocal Tariff
---

# 💰 Reciprocal Tariff

Choose the plan that fits your needs — from Free access to enterprise-scale usage.  
Each plan includes a monthly quota of API requests with transparent limits.  
Monitor your usage easily and upgrade anytime as your demands grow.

## 🏆 Subscription Plans & Rate Limits

| Plan Name | Monthly Request Credits |
| --------- | ----------------------- |
| Free      | 1,000 requests          |
| Sentinel  | 500,000 requests        |
| Guardian  | 10,000,000 requests     |
| Warden    | 100,000,000 requests    |
| Overwatch | 200,000,000 requests    |

**Default Plan:** If no plan is selected, the Free plan applies.

## 📊 Usage Tracking

Your API usage is tracked monthly.  
The counter resets on the first day of each calendar month.

## 🔄 Rate Limit Headers

Each API response includes the following headers:

- `X-RateLimit-Limit` — Total requests allowed this month
- `X-RateLimit-Remaining` — Remaining requests for the current month
- `X-RateLimit-Reset` — ISO timestamp indicating when the limit resets

## 🚫 When Limits Are Reached

If your plan’s request limit is exceeded, the API returns:

- **Status Code:** `429 Too Many Requests`
- **Error Message:** `"Monthly API call limit exceeded"`

## 🔍 Checking Your Usage

To monitor your current usage:

```bash
curl -X GET "http://3.68.132.41:5001/api/tracking/consumption" \
  -H "x-api-key: YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json"
```
