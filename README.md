---
name: Project Knowledge Map
overview: Internal reference map for Quantum Backup & Archive — a monolithic Flask app that backs DICOM studies from Orthanc/PostgreSQL to AWS S3 and provides archive search/download, with SSH-tunneled DB access and role-based auth.
todos:
  - id: ref-entry-config
    content: "Reference: app.py routes + config.py env vars for any future changes"
    status: completed
  - id: ref-backup-flow
    content: "Reference: backup = process_study_chunk (download→upload), not stream_to_s3"
    status: completed
  - id: ref-network
    content: "Reference: SSH tunnel 127.0.0.1:5435 → remote PG:5432; Flask :5000; Orthanc/S3 via env URLs"
    status: completed
  - id: ref-unwired
    content: "Reference: db_utils reports path and stream_to_s3 are not active in current wiring"
    status: completed
isProject: false
---

# Quantum Backup & Archive — Agent Knowledge Map

## What This Project Is

**Quantum Backup & Archive** is a single-process **Flask 3** web app for medical imaging operations (teleradiology). It bridges three external systems:

- **Orthanc** — DICOM PACS; study archive download and bulk delete via REST
- **PostgreSQL** — Orthanc metadata mirror (`orthancstudies`) and reports (`patient_reports`); reached only through an **SSH tunnel**
- **AWS S3** — long-term storage under a structured `data-lake/` prefix

There is **no README**, **no Docker**, and **no CI**. Operational docs live in [`set up.txt`](set%20up.txt) and [`notes.txt`](notes.txt). Config is loaded from a local **`.env`** file (not in repo).

```mermaid
flowchart TB
    Browser[Browser :5000] --> Flask[app.py Flask]
    Flask --> Auth[users.json session auth]
    Flask --> ArchiveFlow[Archive tab S3 search]
    Flask --> BackupFlow[Backup tab Orthanc to S3]
    BackupFlow --> Orthanc[Orthanc REST ORTHANC_URL]
    BackupFlow --> PG[(PostgreSQL orthancstudies)]
    ArchiveFlow --> S3[AWS S3 S3_BUCKET_NAME]
    BackupFlow --> S3
    Flask --> SSH[SSH tunnel :22]
    SSH --> PG
    PG -.-> LocalBind[127.0.0.1:5435]
    Flask --> LocalBind
```

---

## Repository Layout (15 files)

| Path | Role |
|------|------|
| [`app.py`](app.py) | **Main entry point** — all HTTP routes, backup orchestration, auth, SSE progress |
| [`config.py`](config.py) | **Central config** — loads `.env`, exposes `config` singleton |
| [`requirements.txt`](requirements.txt) | Python deps (first ~9 lines are app-relevant; rest is bloated venv export) |
| [`users.json`](users.json) | Plaintext user store (username, password, role, optional institution) |
| [`templates/index.html`](templates/index.html) | Full UI — Archive + Backup tabs, client JS for backup/delete |
| [`static/styles.css`](static/styles.css) | Layout, notifications, dark mode, backup modal |
| [`static/institutions.json`](static/institutions.json) | Institution dropdown values (must match S3 path prefixes) |
| [`static/quantum-logo.svg`](static/quantum-logo.svg) | Branding |
| [`utils/orthanc_utils.py`](utils/orthanc_utils.py) | Orthanc API, SSH tunnel, DB study listing, download/stream/delete |
| [`utils/s3_utils.py`](utils/s3_utils.py) | S3 client, upload (incl. multipart), search, key generation |
| [`utils/db_utils.py`](utils/db_utils.py) | Report fetch from DB, HTML→DOCX/images→S3 (**not wired to UI**) |
| [`utils/processing_utils.py`](utils/processing_utils.py) | Sanitize names, organ extraction, text dedup |
| [`set up.txt`](set%20up.txt) | Ubuntu deployment: venv, `flask run`, cron `@reboot` |
| [`notes.txt`](notes.txt) | Dev notes, known issues, Windows venv path |

---

## Configuration & Network Topology

### Environment variables ([`config.py`](config.py))

| Variable | Purpose |
|----------|---------|
| `ORTHANC_URL`, `ORTHANC_USERNAME`, `ORTHANC_PASSWORD` | Orthanc REST base URL + basic auth |
| `S3_BUCKET_NAME`, `S3_REGION`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` | AWS S3 |
| `FLASK_SECRET_KEY` | Flask session signing (defaults to `'admin'` if unset) |
| `SSH_ADDRESS`, `SSH_USERNAME`, `SSH_PKEY` | SSH jump host + RSA private key (PEM string in env) |
| `REMOTE_BIND_ADDRESS` | Remote host where PostgreSQL listens |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD` | PostgreSQL credentials |
| `MAX_DOWNLOAD_THREADS`, `MAX_UPLOAD_THREADS` | Thread pool sizes (default 10 / 15) |

### Hardcoded network bindings

| Connection | Local | Remote | Notes |
|------------|-------|--------|-------|
| Flask web | `0.0.0.0:5000` | — | HTTP; no TLS in-app |
| SSH tunnel | `127.0.0.1:5435` | `REMOTE_BIND_ADDRESS:5432` | Paramiko RSA key via `setup_ssh_tunnel()` |
| Orthanc | — | `ORTHANC_URL` | `GET .../studies/{id}/archive`, `POST .../tools/bulk-delete` |
| S3 | — | Regional HTTPS API | boto3 client with pool size 100 |

### Backup tuning ([`utils/orthanc_utils.py`](utils/orthanc_utils.py) `BackupConfig`)

- `BACKUP_CHUNK_SIZE` (default 50) — studies per chunk in batch backup
- `DOWNLOAD_CONNECT_TIMEOUT` / `DOWNLOAD_READ_TIMEOUT` (30s / 3600s)
- `RETRY_ATTEMPTS`, `RETRY_BACKOFF`, `MAX_RETRY_DELAY` — tenacity on Orthanc downloads

### S3 key layout ([`utils/s3_utils.py`](utils/s3_utils.py) `generate_s3_key`)

```
data-lake/{institution}/{modality}/{organ}/{YYYYMMDD}/{patient}/{study_id}.zip
```

- `organ` comes from [`processing_utils.extract_organ_name`](utils/processing_utils.py) against a fixed `ORGANS` list, else `"Others"`
- Legacy reports: `reportslist/` (optional "Old Reports" archive search)
- Report artifacts (db_utils): `{study_folder}/reports/*.docx`, `*.jpg`

---

## Wiring & Integration Patterns

### 1. Flat imports — no DI, no service layer

```
app.py
  ├── config.config
  ├── utils.s3_utils     (search, upload, get_s3_client, generate_s3_key)
  ├── utils.orthanc_utils (fetch, download, stream, delete, SSH, backup_config)
  ├── utils.db_utils     (fetch_report_details — imported but unused)
  └── utils.processing_utils (sanitize, normalize_name)
```

Global singletons:
- `s3_client` in `app.py` (module init)
- `backup_tracker` (`BackupProgressTracker`) in `app.py`
- `ssh_tunnel` global in `orthanc_utils.py`
- `config` singleton in `config.py`

### 2. Flask lifecycle hooks

```403:422:app.py
from utils.orthanc_utils import setup_ssh_tunnel, close_ssh_tunnel
# ...
@app.before_request
def setup_tunnel():
    # Opens SSH tunnel once on first request

@app.teardown_appcontext
def teardown_tunnel(exception=None):
    close_ssh_tunnel()  # Runs per request context — may reopen tunnel each request

@app.before_request
def require_login():
    # Redirects to /login except login + static
```

### 3. HTTP API surface

| Route | Method | Function |
|-------|--------|----------|
| `/` | GET/POST | Archive search (GET query params) or fetch studies for backup (POST `fetch_studies`) |
| `/login`, `/logout` | GET/POST | Session auth from `users.json` |
| `/download_selected` | POST | ZIP selected S3 keys into memory, stream to browser |
| `/api/backup_studies` | POST JSON | Start background backup thread; returns `task_id` |
| `/api/backup_progress` | GET SSE | `text/event-stream` progress by `task_id` |
| `/delete_studies` | POST form | Bulk Orthanc delete via `delete_study()` |

### 4. Backup pipeline (active path)

```mermaid
sequenceDiagram
    participant UI as index.html
    participant API as app.py
    participant DB as orthanc_utils PG
    participant Orth as Orthanc
    participant S3 as s3_utils

    UI->>API: POST fetch_studies form
    API->>DB: fetch_study_list_by_date_range
    DB-->>API: studies_list
    UI->>API: POST /api/backup_studies JSON
    API->>API: threading.Thread process_study_batch
    UI->>API: EventSource /api/backup_progress
    loop Each chunk of CHUNK_SIZE
        API->>Orth: download_file per study parallel
        API->>S3: upload_to_s3 parallel
        opt auto_delete
            API->>Orth: delete_study
        end
    end
    API-->>UI: SSE complete event
```

**Important implementation notes:**
- **`process_study_chunk`** (used by batch backup) does **download → upload** with separate thread pools — it does **not** call `stream_to_s3`
- **`process_single_study`** (has stream-first + fallback logic) exists but is **never called** — dead code
- **`stream_to_s3`** imports `from utils.s3_utils import s3_client` but `s3_utils` has no module-level `s3_client` — would fail if that path were used
- Frontend sends study rows as pseudo-dict strings; API parses with `re.findall(r'(\w+):\'(.*?)\'', study)`

### 5. Archive pipeline

1. GET `/` with `search_patient_name`, `search_study_date`, optional `search_end_date`, `institution`, `oldreports`
2. `search_files_by_patient_and_date` — `list_objects_v2` under `data-lake/{institution}/`, filter by normalized patient name + date
3. Results parsed into table columns (institution, modality, organ, date, patient, file)
4. POST `/download_selected` — fetches each key from S3, builds in-memory ZIP

### 6. Database access — two tunnel strategies

| Caller | Tunnel approach |
|--------|-----------------|
| `fetch_study_list_by_date_range` | Shared global tunnel via `setup_ssh_tunnel()` (RSA key parsed from string) |
| `fetch_report_details` (db_utils) | Own `SSHTunnelForwarder` context per query; passes `ssh_pkey` as raw string (may differ from orthanc_utils parsing) |

**Tables used:**
- `orthancstudies` — columns mapped to Orthanc-like dict with `"ID"` = `studyid`
- `patient_reports` — `reportdetails` HTML by `study_UIDs`

### 7. Frontend integration ([`templates/index.html`](templates/index.html))

- Server-rendered Jinja2 + Bootstrap 5 CDN
- **Archive tab**: GET form → S3 search results table → checkbox download
- **Backup tab**: POST fetch studies → table → `fetch('/api/backup_studies')` + `EventSource` progress modal
- **Delete**: `fetch('/delete_studies')` with form data (parses `ParentPatient:'{id}'` — may mismatch DB field `"ID"`)
- Loads [`static/institutions.json`](static/institutions.json) via client fetch for dropdowns
- Role gating: Backup tab hidden for `tech admin` and `telerapp manager no backup`; tech admin locked to session institution

### 8. Auth & roles ([`users.json`](users.json))

| Role | Backup | Archive | Institution scope |
|------|--------|---------|-------------------|
| `administrator` | Yes | Yes | All |
| `telerapp manager` | Yes | Yes | All |
| `telerapp manager no backup` | No | Yes | All |
| `tech admin` | No | Yes | Locked to user's `institution` |

Plaintext password comparison; session stores `{username, role, institution}`.

---

## Module Deep-Dive

### [`app.py`](app.py) (~696 lines)

- **`BackupProgressTracker`**: thread-safe in-memory dict for SSE (`completed`, `total`, `failed`, `successful`, etc.)
- **`process_study_batch` → `process_study_chunk` → `process_upload`**: active backup path
- **`process_single_study`**: unused alternative with streaming
- **`download_selected`**: in-memory ZIP from S3
- **`index`**: dual-mode route (archive GET search + backup POST fetch)
- Entry: `app.run(host='0.0.0.0', port=5000, debug=True)` or `FLASK_APP=app.py flask run`

### [`utils/orthanc_utils.py`](utils/orthanc_utils.py)

- `get_orthanc_session()` — requests Session with urllib3 retries
- `fetch_study_list_by_date_range(start, end, modality?, institution?)` — SQL on `orthancstudies`
- `download_file(study_id)` — stream to temp ZIP, tenacity retries, 8MB chunks
- `stream_to_s3(study_id, s3_key)` — direct Orthanc→S3 (broken import; unused in active path)
- `delete_study(study_id)` — `POST /tools/bulk-delete`

### [`utils/s3_utils.py`](utils/s3_utils.py)

- `get_s3_client()` — boto3 with tuned pool/timeouts
- `upload_to_s3` — MD5 for files &lt;50MB; `upload_large_file` multipart above that
- `search_files_by_patient_and_date` — prefix list + patient/date filter; optional `reportslist/`
- `generate_s3_key` — path builder using sanitize + organ extraction
- Report helpers: `upload_docx_to_s3`, `upload_image_to_s3`, `upload_report_to_s3` (used by db_utils only)

### [`utils/db_utils.py`](utils/db_utils.py) — disconnected feature

- `fetch_report_details(patient_name, study_date, Study_Instance_UIDs, s3_key)` — query `patient_reports`, convert HTML to DOCX + extract base64 JPEGs to S3
- `process_and_upload_docx` — BeautifulSoup + python-docx pipeline
- Imported in `app.py` line 18 but **never invoked** — reports backup is not exposed in UI

### [`utils/processing_utils.py`](utils/processing_utils.py)

- `sanitize(s)` — non-alphanumeric → `-`
- `normalize_name(name)` — lowercase alphanumeric only (search matching)
- `extract_organ_name(study_description)` — regex against `ORGANS` list
- `deduplicate_text(text)` — line dedup for reports

---

## Deployment ([`set up.txt`](set%20up.txt))

1. `python3 -m venv venv && source venv/bin/activate`
2. `pip install -r requirements.txt` (minimal subset: Flask, boto3, requests, psycopg2, sshtunnel, paramiko, tenacity, python-dotenv, bs4, python-docx)
3. Create `.env` with all config vars
4. Run: `FLASK_APP=app.py flask run --host=0.0.0.0 --port=5000`
5. Optional: `start_flask.sh` + cron `@reboot` for auto-start on Ubuntu
6. Gunicorn listed in requirements but not configured in-repo

**Windows dev** ([`notes.txt`](notes.txt)): `.\studies-backup-app\Scripts\activate` then `flask run`

---

## Known Gaps & Risks (for future work context)

- No README; credentials in committed `users.json` (plaintext passwords)
- `stream_to_s3` broken import; active backup never uses streaming anyway
- `process_single_study` dead code; chunk path always downloads to disk first
- `fetch_report_details` imported but unwired
- SSH tunnel torn down every request (`teardown_appcontext`) — may cause reconnect overhead
- Institution DICOM tag inconsistency noted in `notes.txt`
- `requirements.txt` contains unused heavy packages (TensorFlow, PyTorch, etc.)

---

## Quick "Where Do I Look?" Index

| Task | Start here |
|------|------------|
| Add/modify HTTP route | [`app.py`](app.py) |
| Change env/network settings | [`config.py`](config.py) + `.env` |
| Orthanc download/delete behavior | [`utils/orthanc_utils.py`](utils/orthanc_utils.py) |
| S3 path or search logic | [`utils/s3_utils.py`](utils/s3_utils.py) |
| DB query for study list | `fetch_study_list_by_date_range` in orthanc_utils |
| Report processing | [`utils/db_utils.py`](utils/db_utils.py) |
| UI / client-side backup flow | [`templates/index.html`](templates/index.html) |
| User roles / auth | [`users.json`](users.json) + `require_login` in app.py |
| Institution dropdown | [`static/institutions.json`](static/institutions.json) |
| Deploy on server | [`set up.txt`](set%20up.txt) |
