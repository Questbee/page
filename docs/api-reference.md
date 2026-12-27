# Questbee API Reference

---

## Base URL

```
http://<your-server>:8000/api/v1
```

Replace `<your-server>` with your server's IP or domain. In local development use `localhost`.

Interactive documentation (Swagger UI) is available at `http://<your-server>:8000/docs`.

---

## Authentication

### JWT (Web Dashboard Users)

Obtain a token via `POST /auth/login`. Pass it in all subsequent requests:

```
Authorization: Bearer <access_token>
```

Access tokens expire after 15 minutes. Use `POST /auth/refresh` with the refresh token to get a new one.

### API Keys (Headless / IoT)

API keys are created in the dashboard under **API Keys**. Pass the key in every request:

```
X-API-Key: <your_key>
```

> The key is shown only once at creation time. Store it securely.

### Device Token (Mobile App)

The mobile app receives a device token during QR-code pairing. The app sends it in the `X-Device-Token` header.

---

## Auth Endpoints

### Login
```
POST /auth/login
```
**Request:**
```json
{ "email": "admin@example.com", "password": "your_password" }
```
**Response:**
```json
{
  "access_token": "eyJ...",
  "refresh_token": "eyJ...",
  "token_type": "bearer"
}
```

---

### Refresh Token
```
POST /auth/refresh
```
**Request:** `{ "refresh_token": "eyJ..." }`
**Response:** New `access_token`.

---

### Logout
```
POST /auth/logout
```
Invalidates the current session. No request body needed.

---

### Change Password
```
POST /auth/change-password
```
**Request:**
```json
{ "current_password": "old", "new_password": "NewPass123!" }
```

---

### Get Current User
```
GET /auth/me
```
Returns the authenticated user's profile.

---

## Projects

### List Projects
```
GET /projects
```

### Get Project
```
GET /projects/<project_id>
```

### Create Project
```
POST /projects
```
```json
{ "name": "2026 Census" }
```

### Delete Project
```
DELETE /projects/<project_id>
```

---

## Forms

### List Forms
```
GET /forms
```

| Parameter | Required | Description |
|---|---|---|
| `project_id` | No | Filter by project |

**Response:**
```json
[
  {
    "id": "uuid",
    "name": "Household Survey",
    "project_id": "uuid",
    "published": true,
    "created_at": "2026-03-17T10:00:00Z"
  }
]
```

---

### Get Form
```
GET /forms/<form_id>
```
Returns the form with its current schema.

---

### Create Form
```
POST /forms
```
**Request:**
```json
{
  "project_id": "uuid",
  "name": "Household Survey",
  "schema": {
    "title": "Household Survey",
    "fields": [
      { "id": "full_name", "type": "text", "label": "Full Name", "required": true },
      { "id": "gps", "type": "geopoint", "label": "GPS Location" }
    ]
  }
}
```

---

### Update Form (Draft)
```
PUT /forms/<form_id>
```
Updates the form name or schema while it is in draft state.

---

### Publish Form
```
POST /forms/<form_id>/publish
```
Freezes the current draft as an immutable published version. Mobile apps download the new version on next sync.

---

### List Form Versions
```
GET /forms/<form_id>/versions
```
Returns all published versions for the form, newest first.

---

### Webhooks

#### Create Webhook
```
POST /forms/<form_id>/webhooks
```
**Request:**
```json
{ "url": "https://your-system.com/hook", "secret": "optional_signing_secret" }
```
The webhook fires with a POST to the given URL on every new submission. The body is the full submission JSON.

#### List Webhooks
```
GET /forms/<form_id>/webhooks
```

#### Delete Webhook
```
DELETE /forms/<form_id>/webhooks/<webhook_id>
```

---

## Studies, templates and public links

These need a signed-in admin or manager.

| Request | What it does |
|---|---|
| `GET` or `PUT /projects/<project_id>/study` | Title, summary, methods, authors with ORCID, ethics, funding, licence, DOI |
| `PUT /projects/<project_id>/public-page` | Turns the study's page on or off: `{ "on": true }` |
| `PUT /forms/<form_id>/public` | Opens or closes the public link: `{ "open": true, "consent": "...", "thanks": "..." }` |
| `GET /templates`, `GET /templates/<key>` | The built-in templates |
| `POST /xlsform/import` | Reads an XLSForm (`file`) and returns `schema` and `report`. Saves nothing |
| `GET /forms/<form_id>/xlsform` | The form as XLSForm |

Anyone can use these, with no account. They never return answers.

| Request | What it does |
|---|---|
| `GET /public/forms/<token>` | An open form, with its consent text |
| `POST /public/forms/<token>/submit` | Sends answers. Limited to 60 a minute from one address |
| `GET /public/studies/<slug>` | The study's page |

---

## Submissions

### List Submissions

```http
GET /submissions/
```

| Parameter | Required | Description |
|---|---|---|
| `form_id` | No | Filter by form |
| `status` | No | `new`, `approved`, `flagged` or `rejected` |
| `page` | No | Starts at 1 |
| `per_page` | No | Records per page (default: 50) |

Field workers get only their own records.

---

### Get Submission
```
GET /submissions/<submission_id>
```
Returns full submission data including the list of attached media files.

---

### Submit (Single)

```http
POST /submissions/
```

```json
{
  "form_version_id": "uuid",
  "local_uuid": "made-by-your-device",
  "data_json": { "site": "R-07", "position": { "latitude": -0.2295, "longitude": -78.5243 } },
  "started_at": "2026-12-20T14:31:00Z",
  "collected_at": "2026-12-20T14:35:00Z"
}
```

Sending the same `local_uuid` again does not make a second record.

---

### Bulk Sync (Mobile)

```http
POST /submissions/bulk
```

Sends many records at once, as `{ "submissions": [...] }`. Needs the `X-Device-Token` header of a paired phone. Each record is handled on its own, and the reply lists what was `accepted`, `ignored` (already there) and in `errors`.

---

## Review and corrections

| Request | What it does |
|---|---|
| `POST /submissions/review` | `{ "ids": ["..."], "status": "approved", "note": "..." }`. Returns the previous status of each |
| `PATCH /submissions/<submission_id>/answers` | `{ "field_id": "ph", "value": 7.4, "reason": "Misread meter" }`. The old value is kept, and calculations are redone |
| `GET /forms/<form_id>/results` | A summary of each question, points for a map and records worth checking |

---

## Export

All export endpoints accept the following query parameters:

| Parameter | Required | Description |
|---|---|---|
| `form_id` | Yes | Form to export |
| `from` | No | ISO 8601 date — start of range |
| `to` | No | ISO 8601 date — end of range |

### Research package
```
GET /submissions/export/research
```
Tables, codebook, scripts and metadata in one ZIP. See [From records to a dataset](research-data.md).

| Parameter | Description |
|---|---|
| `share` | `true` prepares it to publish: no personal questions, photos or rejected records, and rounded positions |
| `places` | Decimals kept in shared positions, 0 to 4 (default: 2, about 1 km) |
| `media` | `false` leaves the photos out |

### Export CSV
```
GET /submissions/export/csv
```
Returns a ZIP file containing:
- `<form_name>.csv` — one row per submission; media fields show the `media_file_id`
- `<form_name>_<repeat_field>.csv` — one file per repeat group field

Column headers use field labels. Duplicate labels get the field ID appended in parentheses.

`select_multiple` values are pipe-separated (`A|B|C`). `geopoint` flattens to four columns (`_lat`, `_lng`, `_alt`, `_accuracy`). Submissions where a media file was not uploaded yet show `[upload_missing]`.

### Export GeoJSON
```
GET /submissions/export/geojson
```
Returns a GeoJSON `FeatureCollection`. Each GPS field type produces features:
- `geopoint` → `Point`
- `geotrace` → `LineString`
- Route fields → `LineString` with telemetry in `properties`

All non-spatial submission fields are included as feature properties.

### Export GPX
```
GET /submissions/export/gpx
```
Returns a GPX file. Route fields become `<trk>` elements with `<trkseg>` breaks at pause boundaries.

### Export Media Files
```
GET /submissions/export/media
```
Returns a ZIP archive containing all uploaded media files organized as `media/<submission_id>/<field_id>/<filename>`, plus a `media/index.csv` mapping each file to its submission and field.

### Export Full Package
```
GET /submissions/export/package
```
Returns a single ZIP combining all of the above: CSV files, GeoJSON, GPX, and the full media archive.

---

## Media

### Upload Media File

```http
POST /media/upload
```

Sent as `multipart/form-data` by a paired phone, with its `X-Device-Token`. To attach a file from a signed-in session, use `POST /media/attach` with the same fields.

| Field | Description |
|---|---|
| `file` | The file |
| `submission_id` | The id the server gave to the record |
| `field_name` | The id of the question |

```json
{ "id": "uuid", "storage_path": "...", "mime_type": "image/jpeg", "size_bytes": 204800 }
```

Sending the same file again returns the one already there.

### Get Media File
```
GET /media/<media_id>
```
Returns the file with appropriate `Content-Type`. Requires authentication.

---

## Headless API (IoT / Automation / AI)

The headless API is the external integration surface for automated data collection. It uses API key authentication and is intentionally scoped to **read structure + submit data** — form and project management is only available through the web dashboard.

All of them accept the same header:
```
X-API-Key: <your_key>
```

---

### List Projects
```
GET /headless/projects
```
Returns all projects visible to the API key's tenant.

**Response:**
```json
[
  { "id": "uuid", "name": "Rural Census 2026", "description": "..." }
]
```

---

### List Forms
```
GET /headless/forms
```

| Parameter | Required | Description |
|---|---|---|
| `project_id` | No | Filter by project |

Returns only **published** forms.

**Response:**
```json
[
  {
    "id": "uuid",
    "name": "Household Survey",
    "project_id": "uuid",
    "version_num": 3
  }
]
```

---

### Get Form Schema
```
GET /headless/forms/<form_id>/schema
```
Returns the full published schema for the form — field types, labels, options, validation rules, and conditional logic. Use this to understand what data a `submit` call should contain.

**Response:**
```json
{
  "id": "uuid",
  "name": "Household Survey",
  "version_num": 3,
  "schema": {
    "version": 1,
    "title": "Household Survey",
    "fields": [
      { "id": "full_name", "type": "text", "label": "Full Name", "required": true },
      { "id": "has_water", "type": "select_one", "label": "Running water?",
        "options": [{"value": "yes", "label": "Yes"}, {"value": "no", "label": "No"}] }
    ]
  }
}
```

---

### Submit Data
```
POST /headless/submit
```

**Request:**
```json
{
  "form_id": "uuid",
  "data_json": { "full_name": "Maria Lopez", "has_water": "yes" },
  "collected_at": "2026-03-22T14:35:00Z",
  "local_uuid": "device-generated-uuid"
}
```

`local_uuid` is optional but recommended — resubmitting the same UUID is silently ignored (idempotency).

The payload is validated against the form's published schema before being stored.

**Response (201):**
```json
{ "status": "accepted", "id": "uuid" }
```

**Python example (full flow):**
```python
import requests

BASE = "http://your-server:8000/api/v1/headless"
HEADERS = {"X-API-Key": "your_key_here"}

# 1. Discover forms
projects = requests.get(f"{BASE}/projects", headers=HEADERS).json()
forms = requests.get(f"{BASE}/forms", headers=HEADERS,
                     params={"project_id": projects[0]["id"]}).json()

# 2. Read the schema
schema = requests.get(f"{BASE}/forms/{forms[0]['id']}/schema", headers=HEADERS).json()

# 3. Submit
response = requests.post(f"{BASE}/submit", headers=HEADERS, json={
    "form_id": forms[0]["id"],
    "data_json": {"full_name": "Maria Lopez", "has_water": "yes"},
})
print(response.json())  # {"status": "accepted", "id": "..."}
```

---

## Reading answers from R or Python

```http
GET /headless/forms/<form_id>/records.csv
```

One row per record, with question ids as column names, and rejected records left out. The key needs the `data:read` scope.

```python
import io, pandas as pd, requests

r = requests.get(
    "https://your-server/api/v1/headless/forms/FORM_ID/records.csv",
    headers={"X-API-Key": "your_key_here"},
)
r.raise_for_status()
records = pd.read_csv(io.StringIO(r.text))
```

> A key that reads answers opens all of them, personal ones included. Keep it out of scripts you share.

---

## API Keys

### Create API Key

```http
POST /api-keys/
```

```json
{ "scopes": ["headless:submit"] }
```

`headless:submit` lets the key send records and `data:read` lets it read them. The reply has the key itself, which is shown only once.

### List API Keys
```
GET /api-keys
```
Returns keys without secrets.

### Revoke API Key
```
DELETE /api-keys/<key_id>
```

---

## Settings

### Generate Mobile Pairing Token
```
POST /settings/mobile/pairing-token
```
Generates a short-lived token for QR-code pairing. The token embeds the caller's user identity so the mobile device is pre-authenticated.

**Response:**
```json
{
  "token": "abc123...",
  "expires_at": "2026-03-22T11:30:00Z",
  "user_id": "uuid",
  "user_email": "manager@org.com"
}
```

### List Connected Devices
```
GET /settings/mobile/devices
```
Returns all non-revoked paired devices. Admins and managers see all devices; field workers see only their own.

### Revoke Device
```
DELETE /settings/mobile/devices/<device_id>
```
Immediately invalidates the device token. The device will be unable to sync until re-paired.

### Get Server URL
```
GET /settings/mobile/server-url
```

### Set Server URL
```
PUT /settings/mobile/server-url
```
```json
{ "server_url": "https://your-domain.com" }
```

---

## Users

### List Users
```
GET /users
```

### Create User
```
POST /users
```
```json
{ "email": "worker@org.com", "password": "Pass123!", "role": "field_worker" }
```
Roles: `admin`, `manager`, `field_worker`.

### Delete User
```
DELETE /users/<user_id>
```

---

## Health Check

```
GET /health
```
```json
{ "status": "ok", "database": "connected", "timestamp": "2026-03-22T10:00:00Z" }
```

---

## Mobile Pairing

```
POST /mobile/pair
```
Called by the mobile app after scanning a QR code.

**Request:**
```json
{ "token": "abc123...", "device_label": "Samsung Galaxy A55" }
```
**Response:**
```json
{
  "device_token": "eyJ...",
  "user_id": "uuid",
  "user_email": "manager@org.com"
}
```

### Mobile: Download Forms
```
GET /mobile/forms
```
Returns all published forms assigned to the authenticated device's user. Used by the mobile app on initial pair and subsequent syncs.

---

## Error Codes

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No content (successful delete) |
| 400 | Bad request — invalid input |
| 401 | Unauthorized — missing or invalid credentials |
| 403 | Forbidden — authenticated but not allowed |
| 404 | Not found |
| 409 | Conflict — e.g. duplicate `local_uuid` (treated as success, not an error, in bulk sync) |
| 422 | Validation error — payload failed schema check |
| 500 | Server error |

---

## See Also

- [Architecture](architecture.md) — How the API fits into the system
- [Getting Started](getting-started.md) — First setup and dashboard walkthrough
- [Deployment Guide](deployment.md) — Production configuration
