# NICUWatch Comply — Integration API Reference
**v2.4.1** (internal — last updated properly was v2.2, Keisha has been doing the changelog I think)

> ⚠️ **DRAFT** — sections marked [TODO] are incomplete. Don't give this to Ascension before I finish the WebSocket part. — Tomás

---

## Overview

NICUWatch Comply exposes a REST API and a WebSocket feed for real-time compliance event streaming. This document is for third-party EHR vendors (Epic, Cerner, Meditech, whatever), scheduling systems (Kronos, API Healthcare, ShiftWizard), and any other integration partner who needs to pull staffing ratios, credential status, or push schedule data into our system.

Base URLs:

| Environment | URL |
|---|---|
| Production | `https://api.nicuwatch-comply.io/v2` |
| Staging | `https://staging.api.nicuwatch-comply.io/v2` |
| Dev | `http://localhost:8741/v2` (ask Priya for the docker-compose) |

All requests must be over HTTPS in production. We had an incident in Q1 where someone hit the staging endpoint over HTTP and we got dinged in the audit log. Don't do that.

---

## Authentication

We use Bearer tokens. Get one from the `/auth/token` endpoint or from the admin portal. Tokens expire in 3600 seconds. Refresh tokens last 30 days unless the compliance officer revokes them manually (which they do, constantly, for reasons I don't fully understand).

```
Authorization: Bearer <your_token_here>
```

### Getting a Token

```
POST /auth/token
Content-Type: application/json

{
  "client_id": "your_client_id",
  "client_secret": "your_client_secret",
  "grant_type": "client_credentials"
}
```

Response:
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "staffing:read compliance:read schedule:write"
}
```

Example creds for staging (TODO: move these to the partner portal, CR-2291):
```
client_id: nwc_stg_partner_demo
client_secret: nwc_csk_8x2KpRm4TvL9qJ3nF7yBc0dW6hA1eI5gN
```

---

## Rate Limiting

100 requests/minute per client. 2000/hour. If you're hitting limits you're probably polling wrong — use the WebSocket feed instead. See Keisha's note in Jira NICU-448 about Epic's integration team hammering the ratio endpoint every 5 seconds. Non sei matto? Use the WebSocket.

Headers returned on every response:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1720915200
```

---

## Endpoints

### Staffing Ratios

#### GET /units/{unit_id}/ratios/current

Returns the current nurse:patient ratio for a unit. This is the one everyone actually cares about for JCAHO.

**Path params:**
- `unit_id` — string, required. Get this from `/units` list endpoint (see below). Do NOT hardcode unit IDs — they changed in the migration last February and nobody told the Cerner team for three weeks.

**Query params:**
- `shift` — `day | evening | night` (optional, defaults to current shift based on server time, UTC)
- `include_charge` — `true | false` — whether to count charge nurse in ratio. Default `false`. JCAHO says don't include charge, some state regs say do. Check with your compliance team. Not our problem.

**Response:**
```json
{
  "unit_id": "nicu-l3-north",
  "unit_name": "NICU Level III North",
  "shift": "night",
  "as_of": "2026-07-14T02:17:43Z",
  "ratio": {
    "nurses_on_duty": 6,
    "patients_census": 10,
    "ratio_value": "1:1.67",
    "compliant": true,
    "threshold": "1:2",
    "margin": 0.33
  },
  "warnings": []
}
```

When `compliant: false`, the `warnings` array will have objects like:
```json
{
  "code": "RATIO_BREACH",
  "severity": "critical",
  "message": "Current ratio 1:2.5 exceeds maximum 1:2 for Level III NICU",
  "triggered_at": "2026-07-14T01:44:00Z",
  "must_resolve_by": "2026-07-14T01:59:00Z"
}
```

The `must_resolve_by` field is 15 minutes from breach per CMS CoP §482.13. Dispatch whatever your system does when this fires. Don't just log it. I mean it.

---

#### GET /units

List all units the client has access to. Pagination via cursor (not offset — we had to change this in v2.1 after the list got too long for some hospital systems, JIRA-8827).

```
GET /units?limit=25&cursor=<opaque_cursor>
```

```json
{
  "data": [
    {
      "id": "nicu-l3-north",
      "name": "NICU Level III North",
      "level": 3,
      "facility_id": "mercy-general-chicago",
      "bed_count": 14,
      "active": true
    }
  ],
  "next_cursor": "dXNlcjoxMDM=",
  "has_more": true
}
```

---

### Staff / Credentials

#### GET /staff/{staff_id}/credentials

This is the one Dmitri was asking about last week. Returns credential status for a staff member. Pulls from our credentialing module which syncs nightly from whatever source of truth the hospital configures (usually symplr or HealthStream).

**TODO: add the filter params here — I forget which ones we exposed. Check the OpenAPI spec in `/specs/v2.yaml`.**

```json
{
  "staff_id": "RN-00441",
  "name": "Redacted in external docs",
  "credentials": [
    {
      "type": "RN_LICENSE",
      "state": "IL",
      "number": "041-XXXXXX",
      "status": "active",
      "expires": "2027-04-30",
      "days_until_expiry": 290,
      "alert_threshold_days": 60
    },
    {
      "type": "NRP",
      "status": "active",
      "expires": "2027-01-15",
      "days_until_expiry": 185,
      "alert_threshold_days": 30
    }
  ],
  "overall_compliant": true,
  "next_expiring": "NRP on 2027-01-15"
}
```

Credential types we track — incomplete list, ask Fatima for the full enum:
- `RN_LICENSE`
- `NRP` (Neonatal Resuscitation Program — mandatory for all NICU staff, no exceptions)
- `S.T.A.B.L.E`
- `BLS`
- `ACLS` (Level III only)
- `UNIT_ORIENTATION` (internal, not a real cert but we track it anyway per NICU-331)

---

#### POST /staff/{staff_id}/credentials

Push a credential update. Used when your HR system is the source of truth and you want to push to us instead of us pulling. Honestly the pull model is cleaner, Tomás and I argued about this for two days in March, we compromised on supporting both.

```json
{
  "type": "NRP",
  "status": "active",
  "issued": "2025-01-10",
  "expires": "2027-01-10",
  "issuing_body": "AAP",
  "verification_id": "NRP-2025-00984-IL",
  "document_url": "https://your-dms.example.com/certs/nrp-00984.pdf"
}
```

Returns 200 with the updated credential object or 422 if validation fails. If you get a 422 with `code: CREDENTIAL_CONFLICT` it means we already have a newer record from another source — you'll need to set `force: true` to overwrite, but please don't do that without understanding why there's a conflict first. C'est votre problème, pas le nôtre.

---

### Schedule

#### GET /schedule

```
GET /schedule?unit_id=nicu-l3-north&date_start=2026-07-14&date_end=2026-07-21
```

Returns scheduled shifts. Format follows the iCalendar-ish structure we invented because none of the standards were quite right. Yes I know. Don't @ me.

#### POST /schedule/import

Bulk import shifts from external scheduling system. Max 500 shifts per request. Accepts the same format as the GET response (round-trip safe).

**TODO: document the field mapping for Kronos and API Healthcare specifically — Priya has the mapping tables somewhere**

---

## WebSocket API

Connect to `wss://api.nicuwatch-comply.io/v2/stream` with your Bearer token as a query param (I know, query param for auth in WS is annoying but the alternatives are worse):

```
wss://api.nicuwatch-comply.io/v2/stream?token=<access_token>&units=nicu-l3-north,nicu-l2-south
```

### Event Types

Once connected you'll receive JSON events. Subscribe to specific event types in the connection handshake:

```json
{
  "type": "subscribe",
  "events": ["ratio.breach", "ratio.resolved", "credential.expiry_alert", "census.change"],
  "units": ["nicu-l3-north"]
}
```

#### ratio.breach

```json
{
  "event": "ratio.breach",
  "ts": "2026-07-14T02:33:01Z",
  "unit_id": "nicu-l3-north",
  "data": {
    "current_ratio": "1:2.5",
    "max_ratio": "1:2",
    "breach_severity": "critical",
    "nurses_needed": 1,
    "escalation_contacts": ["charge_rn", "house_supervisor"]
  }
}
```

#### credential.expiry_alert

Fires when a staff member's credential enters the alert window (configurable per credential type, default 60 days). Also fires again at 30 days and again at expiry. We fire at expiry even if you already got the 60-day and 30-day events because some integrations were silently failing and nobody knew until the surveyor showed up. Never again.

```json
{
  "event": "credential.expiry_alert",
  "ts": "2026-07-14T06:00:01Z",
  "data": {
    "staff_id": "RN-00441",
    "credential_type": "NRP",
    "expires": "2026-09-12",
    "days_remaining": 60,
    "alert_level": "warning"
  }
}
```

### Heartbeat

We send a ping every 30 seconds. You must pong within 10 seconds or we drop the connection. This has caused issues with at least two EHR integrations that didn't handle pings. You know who you are.

### Reconnection

On disconnect, use exponential backoff starting at 1s, cap at 60s. Your cursor position is preserved server-side for 5 minutes — reconnect within that window and you won't miss events. After 5 minutes you'll get a `stream.gap` event on reconnect:

```json
{
  "event": "stream.gap",
  "ts": "2026-07-14T02:45:00Z",
  "data": {
    "gap_start": "2026-07-14T02:38:00Z",
    "gap_end": "2026-07-14T02:45:00Z",
    "message": "Events during this window may have been missed. Recommend polling /units/{id}/ratios/current to reconcile state."
  }
}
```

---

## Error Codes

| Code | HTTP | Meaning |
|---|---|---|
| `AUTH_INVALID` | 401 | Bad or expired token |
| `AUTH_SCOPE` | 403 | Token doesn't have required scope |
| `UNIT_NOT_FOUND` | 404 | Unit ID doesn't exist or client doesn't have access |
| `STAFF_NOT_FOUND` | 404 | Staff ID not found |
| `RATE_LIMITED` | 429 | Slow down |
| `CREDENTIAL_CONFLICT` | 422 | See credential push section |
| `VALIDATION_ERROR` | 422 | Malformed request body |
| `INTERNAL` | 500 | Our fault. Email support@nicuwatch.io and include the `X-Request-Id` header value. |

---

## Webhooks (beta, please don't rely on this in prod yet)

You can register a webhook URL to receive the same events as the WebSocket feed, delivered via HTTP POST. Useful if you can't maintain a persistent WebSocket connection (looking at you, Epic's integration layer).

Register a webhook:
```
POST /webhooks
{
  "url": "https://your-system.example.com/nicuwatch-events",
  "events": ["ratio.breach", "credential.expiry_alert"],
  "secret": "your_hmac_secret_for_verification"
}
```

We sign payloads with HMAC-SHA256. Verify the `X-NICUWatch-Signature` header. If you're not verifying signatures I will personally find out during the next security audit and I will be disappointed.

**TODO: finish the webhook retry/failure docs — blocked since June 2 because Dmitri's rewriting the delivery queue (#441)**

---

## Scopes Reference

| Scope | Description |
|---|---|
| `staffing:read` | Read staffing ratios, census data |
| `staffing:write` | Update census (manual census correction) |
| `schedule:read` | Read schedule data |
| `schedule:write` | Import/modify schedule |
| `credentials:read` | Read staff credential status |
| `credentials:write` | Push credential updates |
| `compliance:read` | Read compliance reports and audit logs |
| `webhooks:manage` | Register/delete webhooks |

Most integrations only need `staffing:read` + `credentials:read`. Don't request scopes you don't need or Fatima will email you and she has strong opinions about the principle of least privilege. She's right but still.

---

## Changelog

- **v2.4.1** — added `margin` field to ratio response. fixed the census.change event not firing when census decremented (NICU-501, this was a bad bug, sorry)
- **v2.4.0** — webhook beta. WebSocket `stream.gap` event. `schedule:write` scope.
- **v2.3.0** — credential push endpoint. bulk import.
- **v2.2.0** — cursor pagination on /units. was breaking for hospitals with >50 units
- **v2.1.0** — I don't remember, check git
- **v2.0.0** — complete rewrite, broke everything, worth it

---

*Questions: slack #api-integrations or open a ticket. Please don't email Tomás directly, he's supposed to be on paternity leave.*