# ChiropteraWatch REST API Reference

**Version:** 2.3.1 (last updated manually, the codegen thing broke again — see #CR-5501)
**Base URL:** `https://api.chiropterawatch.io/v2`

> NOTE: v1 is deprecated as of January. If you're still hitting /v1 endpoints I will find you personally.
> Legacy compat layer still running on port 8081 because Tobias hasn't migrated his field units yet.

---

## Authentication

All endpoints require a bearer token in the `Authorization` header.

```
Authorization: Bearer <your_api_token>
```

Tokens are scoped per survey organization. Get yours from the dashboard or ask Priya — she's the one managing org provisioning until we finish the self-serve flow (blocked since March 14, waiting on legal to approve the ToS language, JIRA-8827).

**Example:**
```
Authorization: Bearer cw_tok_a8f2K9mXpR3tL6qY1bW4nJ7vE0dG5hA
```

---

## Filing & Submission Endpoints

### POST `/filings/submit`

Submit a completed acoustic survey filing to the relevant regulatory body. This is the one everyone actually needs. Finally works as of 2.3.0 after the XSLT nightmare of 2.2.x.

**Request Body** (`application/json`):

| Field | Type | Required | Description |
|---|---|---|---|
| `survey_id` | string (UUID) | ✓ | The survey session identifier |
| `turbine_ids` | array[string] | ✓ | Which turbines are in scope |
| `filing_region` | string | ✓ | One of `EU_DE`, `EU_NL`, `US_PTC`, `UK_SNH`. More coming, supposedly. |
| `contact_ecologist` | string | ✓ | Name of the responsible ecologist — required by EUROBATS annex 7 |
| `detection_file_url` | string (URL) | ✓ | Pointer to the `.wav` analysis package in S3/GCS |
| `suppression_method` | string | | One of `ultrasonic`, `acoustic`, `light`, `shutdown`. Default: `shutdown` |
| `notes` | string | | Free text. Max 4000 chars. Don't put raw call data here, Matteo. |

**Response `200 OK`:**
```json
{
  "filing_id": "fil_7xK2p9Qm",
  "status": "pending_review",
  "estimated_review_days": 12,
  "confirmation_email_sent": true,
  "jurisdiction_ref": "DE-BNatSchG-§44"
}
```

**Response `422 Unprocessable Entity`:**

Means the filing payload failed regulatory schema validation. The `errors` array will tell you which field. Usually it's `contact_ecologist` being blank or `detection_file_url` timing out on our side-fetch. We don't explain why we do the side-fetch. Don't ask.

```json
{
  "errors": [
    {
      "field": "detection_file_url",
      "code": "FETCH_TIMEOUT",
      "message": "Could not retrieve detection package within 8s"
    }
  ]
}
```

---

### GET `/filings/{filing_id}`

Get the current status of a submitted filing.

**Path params:**

- `filing_id` — the `fil_xxx` token from the submit response

**Response:**
```json
{
  "filing_id": "fil_7xK2p9Qm",
  "status": "approved",
  "submitted_at": "2026-04-11T01:44:09Z",
  "reviewed_at": "2026-04-23T09:00:00Z",
  "reviewer_ref": "UBA-2026-4421",
  "download_url": "https://filings.chiropterawatch.io/signed/fil_7xK2p9Qm.pdf"
}
```

**Possible `status` values:**

| Status | Meaning |
|---|---|
| `pending_review` | Waiting in queue |
| `in_review` | Regulator has opened it (we get a webhook, don't poll this) |
| `approved` | 🦇 you're good |
| `rejected` | See `rejection_reasons` array in full response |
| `needs_amendment` | See `amendment_requests` — this is the painful one |

---

### PATCH `/filings/{filing_id}/amend`

Respond to amendment requests. Only callable when status is `needs_amendment`. Trying to call it otherwise returns 409, which I agree is the correct behavior.

**Request Body:**
```json
{
  "amendment_ref": "AMR-2026-003",
  "updated_fields": {
    "notes": "corrected pass count for turbine T-07 per reviewer request",
    "detection_file_url": "https://storage.example.com/updated_T07_corrected.zip"
  }
}
```

---

## Curtailment Schedule Endpoints

These are newer. Treat them with appropriate suspicion.

### POST `/curtailment/schedule`

Set a curtailment window for a turbine during high-risk bat activity periods. The scheduler pushes this down to SCADA within ~90 seconds assuming Lennart's integration is behaving.

**Request Body:**

| Field | Type | Required | Description |
|---|---|---|---|
| `turbine_id` | string | ✓ | |
| `site_id` | string | ✓ | |
| `start_time` | ISO8601 | ✓ | When to begin curtailment |
| `end_time` | ISO8601 | ✓ | When to resume normal operation |
| `trigger_reason` | string | ✓ | One of `acoustic_detection`, `weather_model`, `precautionary`, `regulatory_mandate` |
| `wind_speed_threshold_ms` | float | | Only curtail if wind < N m/s. Defaults to unconditioned. |
| `species_concern` | array[string] | | IUCN codes. `["PTPIP", "BARB"]` etc. |

> Wichtig / important: times are always UTC. We do not accept local time. We have been burned by this. The UTC offset comment in the old docs was wrong and I've deleted it.

**Response `201 Created`:**
```json
{
  "schedule_id": "crt_K4mN8xR2",
  "turbine_id": "T-07",
  "site_id": "site_nordsee_alpha",
  "status": "scheduled",
  "scada_push_status": "queued",
  "created_by": "user_ekoloog@windpark.nl"
}
```

---

### GET `/curtailment/schedule/{schedule_id}`

Fetch a specific curtailment record.

---

### GET `/curtailment/active`

Returns all currently active curtailment windows across your org's sites. Useful for dashboards. Priya uses this for the ops screen.

**Query params:**

- `site_id` (optional) — filter to one site
- `include_upcoming` (boolean, default `false`) — also return schedules starting in the next 6 hours

**Response:**
```json
{
  "active": [
    {
      "schedule_id": "crt_K4mN8xR2",
      "turbine_id": "T-07",
      "start_time": "2026-05-14T21:00:00Z",
      "end_time": "2026-05-15T03:30:00Z",
      "trigger_reason": "acoustic_detection",
      "species_concern": ["PTPIP"]
    }
  ],
  "count": 1
}
```

---

### DELETE `/curtailment/schedule/{schedule_id}`

Cancel a scheduled (not yet active) curtailment. Returns 409 if it's already active — you can't cancel something that's in progress, the turbine is already in curtailed state by then. Call Lennart's team directly if it's an emergency. His number is in the team wiki, not putting it here.

---

## Survey Session Endpoints

### POST `/surveys`

Create a new survey session. This is step 1 of basically everything.

| Field | Type | Required | Description |
|---|---|---|---|
| `site_id` | string | ✓ | |
| `detector_serial` | string | ✓ | Unit serial from the hardware (printed on the back, below the warranty void sticker) |
| `surveyor_name` | string | ✓ | |
| `survey_method` | string | ✓ | `static_passive`, `walked_transect`, `drove_transect`, `roost_count` |
| `target_species` | array[string] | | Leave empty for broadband/all-species surveys |
| `habitat_code` | string | | EUNISv2 habitat code if known |

---

### GET `/surveys/{survey_id}/detections`

Returns the parsed detection events from a survey session. Paginated, 100 per page.

**Query params:**
- `page` (int)
- `species` — filter by IUCN code
- `confidence_min` (float, 0.0–1.0) — filter by classifier confidence. We use 0.7 internally as the reporting threshold but you do you.
- `export_format` — `json` (default) or `csv`

---

## Webhooks

We send webhooks for:

- `filing.status_changed`
- `curtailment.activated`
- `curtailment.completed`
- `detection.high_confidence` (> 0.92, species on Annex IV)

Register your webhook endpoint in the dashboard under Org Settings → Integrations. We do HMAC-SHA256 signing. Header is `X-CW-Signature`. Validate it. Please.

Payload example:
```json
{
  "event": "filing.status_changed",
  "filing_id": "fil_7xK2p9Qm",
  "new_status": "approved",
  "timestamp": "2026-04-23T09:00:00Z"
}
```

Retry policy: 3 attempts, exponential backoff. After that we give up and log it. Check your webhook logs before emailing us asking why you didn't get an event.

---

## Rate Limits

- 120 requests/minute per token
- 10 concurrent detection package fetches per org
- Filing submissions: max 50/day per org (regulatory, not us — see Annex 7 §3.2.1.c, don't shoot the messenger)

Over limit → `429` with `Retry-After` header.

---

## Errors

We try to be consistent. Key codes:

| HTTP | code | Meaning |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Bad request body |
| 401 | `UNAUTHORIZED` | Token missing or expired |
| 403 | `FORBIDDEN` | Token valid but wrong scope |
| 404 | `NOT_FOUND` | |
| 409 | `STATE_CONFLICT` | Action not valid for current resource state |
| 422 | `REGULATORY_SCHEMA_FAIL` | Filing didn't pass jurisdiction validation |
| 429 | `RATE_LIMITED` | |
| 500 | `INTERNAL` | our fault, check status.chiropterawatch.io |

---

## Changelog (recent)

- **2.3.1** — fixed `drove_transect` crashing the detection parser (!!!), added `habitat_code` field, misc
- **2.3.0** — curtailment endpoints, SCADA push integration, species concern filtering. Big release.
- **2.2.9** — honestly don't remember. Something with the XSLT. Dark period.
- **2.2.0** — added UK_SNH jurisdiction support, changed `reviewer_ref` to always be a string (breaking, sorry, we warned you in #CR-4882 for like two months)

---

*Questions → #chiroptera-api in Slack or open a ticket. Do not email me directly at 2am. I mean this.*