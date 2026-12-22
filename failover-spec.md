# LayoutAura Failover Priority Specification (v1.0)

**License:** MIT  
**Canonical URL:** `https://layoutaura.com/failover-spec.md`  
**Companion OpenAPI Spec:** `https://layoutaura.com/openapi.yaml`

This document defines the open, provider-agnostic failover contract used across LayoutAura's SMS, Email, and Push dispatch APIs.

---

## 1. Core Fields

Every send request may opt into automatic failover using the following fields:

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `failover` | `boolean` | `false` | When `true`, dispatch walks the resolved priority chain and stops at the **first provider that succeeds**. |
| `priority_order` | `string[] \| "auto"` | `"auto"` | Ordered list of provider IDs to attempt (e.g. `["android_sms", "msg91", "twilio"]`). `"auto"` uses the App's saved fallback order. |
| `device_priority_order` | `string[] \| "auto"` | `"auto"` | *(SMS / Android Gateway only)* Ordered list of device names or IDs. |
| `sim_priority_order` | `(1 \| 2)[] \| "auto"` | `"auto"` | *(SMS / Android Gateway only)* Ordered list of SIM slots (`[1, 2]` or `[2, 1]`). |

---

## 2. Resolution Algorithm

```text
1. Start with primary provider from endpoint path (e.g. /api/sms/android_sms/send -> "android_sms").
2. If failover === false:
     Attempt ONLY the primary provider and return its result.
3. If failover === true:
     If priority_order is an array:
       chain = deduplicate([primary, ...priority_order])
     Else ("auto"):
       chain = deduplicate([primary, ...app_saved_fallback_order])
4. Filter chain to providers that are ENABLED and CONFIGURED for this App.
5. For each provider in chain:
     result = attemptSend(provider, payload)
     If result.ok === true:
       Return result immediately (short-circuit).
6. If all providers in chain fail:
     Return 502 with error details and attempted providers list.
```

---

## 3. Channel Provider Identifiers

- **SMS:** `android_sms`, `msg91`, `twilio`, `fast2sms`
- **Email:** `sandbox`, `resend`, `brevo`, `msg91`, `hostinger`, `gmail`, `smtp`
- **Push:** `web_push`, `fcm`, `apns`

---

## 4. Example Requests

### SMS Failover (Android SIM → MSG91 → Twilio)
```json
{
  "to": "+919876543210",
  "message": "Your OTP is 4829",
  "failover": true,
  "priority_order": ["android_sms", "msg91", "twilio"],
  "device_priority_order": "auto",
  "sim_priority_order": [1, 2]
}
```

### Push Failover (Web Push → FCM → APNs)
```json
{
  "user_id": "user_a",
  "title": "Payment Received",
  "body": "₹500 added to your wallet.",
  "failover": true,
  "priority_order": ["web_push", "fcm", "apns"]
}
```
