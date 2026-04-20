# Harbor - Detailed Component Interactions & Request Flows

## Request Flow Diagrams

### 1. IMAGE PUSH REQUEST FLOW (Push a Docker image to Harbor)

```
┌────────────────┐
│  Docker Client │ docker push myregistry.com/myproject/myimage:v1.0
└────────┬───────┘
         │
         ▼
┌────────────────┐
│  HTTPS(TLS)    │ Encrypted connection to myregistry.com:443
└────────┬───────┘
         │
         ▼
┌────────────────┐
│    NGINX       │ (Port 443)
│ Reverse Proxy  │ • TLS termination
│                │ • Routes to Registry Service
└────────┬───────┘
         │
         ▼ (Forward to localhost:5000)
┌────────────────────────────────────────┐
│    REGISTRY SERVICE                    │
│    (Docker Distribution Compatible)    │
│                                        │
│ 1. POST /v2/myproject/myimage/blobs/   │ Create blob upload session
│    uploads/                            │
│    └─► Database: Store upload metadata │
│                                        │
│ 2. PATCH /v2/.../uploads/{uuid}        │ Upload blob chunks
│    (Layer content in PATCH requests)   │
│    └─► Blob Storage: Store file        │
│                                        │
│ 3. PUT /v2/.../uploads/{uuid}          │ Complete upload
│    (Include digest)                    │
│    └─► Verify blob integrity           │
│        Database: Mark blob as complete │
│                                        │
│ 4. PUT /v2/myproject/myimage/          │ Upload image manifest
│    manifests/v1.0                      │
│    (JSON config + layer references)    │
│    └─► Database: Store manifest        │
│        Registry DB: Index image        │
│                                        │
│ 5. Return 201 Created (Success)        │
└────────┬───────────────────────────────┘
         │
         ▼ (Event triggered)
┌────────────────────────────────────────┐
│    CORE API SERVICE                    │
│    (Event Handler)                     │
│                                        │
│ Receives "image.push" event:           │
│ • Artifact created → myproject/myimage │
│ • Digest: sha256:xxxxx                 │
│                                        │
│ Controller Action:                     │
│ │                                      │
│ ├─ Update database: Set artifact info  │
│ ├─ Check scan policy                   │
│ └─ If scan_on_push enabled:            │
│    └─ Submit scanning job to queue     │
└────────┬───────────────────────────────┘
         │
         ▼ (Async job)
┌────────────────────────────────────────┐
│    JOB SERVICE (Background Worker)     │
│                                        │
│ Job: SCAN_IMAGE                        │
│ • Image: myproject/myimage:v1.0        │
│ • Digest: sha256:xxxx                  │
│                                        │
│ 1. Pull image from Registry            │
│ 2. Submit to Trivy Scanner             │
│    └─► Scanner: Analyze layers         │
│        Find vulnerabilities            │
│ 3. Store scan results in DB            │
│ 4. Check scan policies                 │
│    └─ If high severity found:          │
│       └─ Tag digest as "unhealthy"     │
│ 5. Send webhook notification           │
│    └─► External webhook endpoint       │
│ 6. Mark job as COMPLETED               │
└────────────────────────────────────────┘
         │
         ▼ (Update Portal)
┌────────────────────────────────────────┐
│    Web Portal (Angular)                │
│    User browsing myproject             │
│                                        │
│ • Polls /api/v2/artifacts for updates  │
│ • Sees new image with status           │
│ • Shows scan results with severity     │
│ • High-risk vulnerabilities highlighted│
└────────────────────────────────────────┘

SUCCESS: Image is now in Harbor and scanned
```

---

### 2. IMAGE PULL REQUEST FLOW

```
┌────────────────┐
│  Docker Client │ docker pull myregistry.com/myproject/myimage:v1.0
└────────┬───────┘
         │
         ▼
┌────────────────┐
│  HTTPS(TLS)    │ Encrypted connection
└────────┬───────┘
         │
         ▼
┌────────────────┐
│    NGINX       │
└────────┬───────┘
         │
         ▼ (Forward to localhost:5000)
┌────────────────────────────────────────┐
│    REGISTRY SERVICE                    │
│                                        │
│ 1. GET /v2/myproject/myimage/          │ Check repo exists
│    manifests/v1.0                      │
│                                        │
│    Database Query:                     │
│    SELECT manifest WHERE tag=v1.0      │
│                                        │
│    Return: Manifest JSON + layer refs  │
│                                        │
│ 2. Docker client iterates layers:      │
│    for each layer_digest:              │
│    │                                   │
│    └─ GET /v2/.../blobs/{digest}       │ Download layer blob
│       └─► Blob Storage: Stream file    │
│           to Docker Engine             │
│                                        │
│ 3. Docker validates digests            │
│ 4. Docker extracts layers to image     │
│                                        │
│ 5. Return 200 OK                       │
└────────┬───────────────────────────────┘
         │
         ▼ (if pull policy set)
┌────────────────────────────────────────┐
│    CORE API (Authorization Check)      │
│                                        │
│ Middleware: Check user can pull        │
│ • Extract user from session/token      │
│ • Query RBAC: user_role + project      │
│ • user has "pull" permission?          │
│ • YES: Allow request to Registry       │
│ • NO: Return 403 Forbidden             │
│                                        │
│ Log Action:                            │
│ • User: admin                          │
│ • Action: pull                         │
│ • Resource: myproject/myimage:v1.0     │
│ • Timestamp: [logged in DB]            │
└────────────────────────────────────────┘

SUCCESS: Image layers downloaded to Docker Engine and extracted

Note: Authorization happens at CORE API layer BEFORE Registry honors request
```

---

### 3. REPLICATION FLOW (Replicate images to another registry)

```
Harbor Web UI: Create Replication Rule
RULE: Pull all images from "DockerHub" repo 
      and push to registry "Local-Mirror"

┌─────────────────────────────────────┐
│  Portal: Replication Policy Create  │
│                                     │
│  POST /api/v2/replication/rules      │
│  {                                  │
│    "name": "sync_dockerhub",        │
│    "src_registry": "dockerhub",     │
│    "src_namespaces": ["library"],   │
│    "dest_registry": "local-mirror", │
│    "trigger": {                     │
│      "type": "scheduled",           │
│      "trigger_settings": {          │
│        "cron": "0 2 * * *"           │ (Daily at 2 AM)
│      }                              │
│    }                                │
│  }                                  │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  CORE API Controller                │
│  (Replication Controller)           │
│                                     │
│ 1. Validate rule                    │
│ 2. Store rule in Database           │
│ 3. If trigger="manual": execute now │
│    If trigger="scheduled": set cron │
│                                     │
│ 4. ScheduleReplicationJob(...):     │
│    └─ Create Job object             │
│    └─ Push to Redis Queue           │
│    └─ Return job_id to user         │
└────────┬────────────────────────────┘
         │
         ▼
┌────────────────────────────────────┐
│  REDIS (Job Queue)                 │
│                                    │
│  Queue: "replication"              │
│  ├─ Job_123: {                     │
│  │    rule_id: 5,                  │
│  │    src_registry: "dockerhub",   │
│  │    dest_registry: "local-mirror"│
│  │  }                              │
│  └─ Waiting for worker...          │
└────────┬────────────────────────────┘
         │ (Worker picks up)
         ▼
┌────────────────────────────────────────┐
│  JOB SERVICE (Worker Thread)           │
│  (Replication Handler)                 │
│                                        │
│ 1. Dequeue job from Redis              │
│ 2. Load replication rule from DB       │
│ 3. Connect to source registry          │
│    (DockerHub using API credentials)   │
│                                        │
│ 4. List images matching filters        │
│    GET https://registry.hub.docker.com/
│    /v2/library/?n=100                  │
│    Result: [ubuntu, nginx, postgres]   │
│                                        │
│ 5. For each image: Check dest registry │
│    GET https://local-mirror/v2/ubuntu/ │
│    manifests/latest                    │
│    └─ Already exists? Skip             │
│    └─ NEW? Copy it                     │
│                                        │
│ 6. For new image:                      │
│    ├─ Pull manifest from source        │
│    ├─ For each blob (layer):           │
│    │  ├─ Check if exists on dest       │
│    │  └─ If not: Download and push     │
│    ├─ Push manifest to dest            │
│    └─ Verify digest matches            │
│                                        │
│ 7. Update job status in DB             │
│    └─ Mark as COMPLETED               │
│ 8. Send webhook if configured          │
│    └─ POST to configured endpoint      │
│       {status: "success", images: 3}   │
└────────┬───────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Database                           │
│                                     │
│ replication_executions:             │
│ ├─ exec_id: 456                     │
│ ├─ rule_id: 5                       │
│ ├─ status: "SUCCEED"                │
│ ├─ src_bytes: 2.3GB                 │
│ ├─ src_artifacts: 3                 │
│ ├─ dest_artifacts: 3                │
│ ├─ start_time: 2024-01-01 02:00:00  │
│ ├─ end_time: 2024-01-01 02:15:30    │
│ └─ failed: 0                        │
└─────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Portal Updates                     │
│  User views Replication tab:        │
│  ✓ Replication succeeded            │
│  ├─ 3 images synced                 │
│  ├─ 2.3GB transferred               │
│  ├─ Duration: 15m 30s               │
│  ├─ Failed: 0                       │
│  └─ Last exec: 2024-01-01 02:00:00  │
└─────────────────────────────────────┘

SUCCESS: All DockerHub library images are now mirrored on local-mirror registry
SCHEDULE: Next sync runs tomorrow at 2 AM (cron: 0 2 * * *)
```

---

### 4. USER LOGIN & AUTHENTICATION FLOW

```
┌──────────────────────────┐
│  Portal: Login Page      │
│  username: admin         │
│  password: ••••••••      │
│  [Login Button]          │
└────────────┬─────────────┘
             │
             ▼ (POST)
┌──────────────────────────────────┐
│  Core API /api/v2/users/login    │
│                                  │
│  Request: {username, password}   │
│           (over HTTPS)           │
│                                  │
│  Middleware:                     │
│  └─ TLS verified                 │
│  └─ No existing session          │
└────────────┬─────────────────────┘
             │
             ▼
┌──────────────────────────────────────────┐
│  Auth Selection Logic                    │
│  (Based on harbor.yml auth_mode)         │
│                                          │
│  if auth_mode == "db":                   │
│  │  └─► DB Authentication Handler        │
│  │      ├─ Query user table              │
│  │      ├─ Hash password with salt       │
│  │      ├─ Compare hash with stored      │
│  │      └─ Match? → YES/NO               │
│  │                                       │
│  elif auth_mode == "ldap":               │
│  │  └─► LDAP Authentication Handler      │
│  │      ├─ Connect to LDAP server        │
│  │      ├─ Bind with user credentials   │
│  │      ├─ Check group membership        │
│  │      └─ Valid? → YES/NO               │
│  │                                       │
│  elif auth_mode == "oidc":               │
│  │  └─► OIDC Authentication Handler      │
│  │      ├─ Redirect to OIDC provider     │
│  │      ├─ Get authorization code        │
│  │      ├─ Exchange for ID token         │
│  │      └─ Verified? → YES/NO            │
│  │                                       │
│  elif auth_mode == "uaa":                │
│  │  └─► UAA Authentication Handler       │
│  │      ├─ Verify with UAA service       │
│  │      └─ Token valid? → YES/NO         │
│  │                                       │
│  elif auth_mode == "authproxy":          │
│  │  └─► Auth Proxy Handler               │
│  │      ├─ Validate with proxy header    │
│  │      └─ Header valid? → YES/NO        │
│                                          │
│  Assuming: auth_mode = "db", verification = SUCCESS
└────────────┬───────────────────────────────┘
             │
             ▼
┌──────────────────────────────────┐
│  Load User from Database         │
│                                  │
│  SELECT * FROM users             │
│  WHERE username='admin'          │
│  ├─ user_id: 1                   │
│  ├─ username: admin              │
│  ├─ email: admin@harbor.local    │
│  ├─ realname: Administrator      │
│  ├─ role_id: 1 (Admin)           │
│  ├─ active: true                 │
│  └─ created_at: 2020-01-01       │
└────────────┬───────────────────────┘
             │
             ▼
┌──────────────────────────────────┐
│  Create Session/Token            │
│                                  │
│  Session Token:                  │
│  {                               │
│    "user_id": 1,                 │
│    "username": "admin",          │
│    "role": "admin",              │
│    "exp": 1672531200,            │
│    "iat": 1672444800             │
│  }                               │
│                                  │
│  Encoded as JWT or Session ID    │
│  Set in HttpOnly secure cookie   │
└────────────┬───────────────────────┘
             │
             ▼
┌──────────────────────────────────────┐
│  Return to Portal                    │
│                                      │
│  Response:                           │
│  ├─ Status: 200 OK                   │
│  ├─ Set-Cookie: session_id=xxxxx     │
│  ├─ Body: { user_id: 1, ... }        │
│                                      │
│  Portal stores in memory:            │
│  └─currentUser = {admin}             │
└────────────┬────────────────────────┘
             │
             ▼
┌──────────────────────────────────┐
│  Portal: Dashboard Loaded        │
│                                  │
│  For each API request now:       │
│  ├─ Automatic cookie included   │
│  ├─ Core API verifies session    │
│  ├─ User is identified           │
│  └─ RBAC checked for resource    │
│                                  │
│  User sees:                      │
│  ├─ Projects (based on perms)    │
│  ├─ Repositories                 │
│  ├─ System Admin options         │
│  └─ (Limited by role)            │
└──────────────────────────────────┘

SUCCESS: User authenticated and authorized
Cookie valid for: 12 hours (or configured TTL)
All subsequent requests include authentication
```

---

## Database Relationships

### **Core Tables**

```
┌─────────────────────────────────────┐
│          users                      │
├─────────────────────────────────────┤
│ user_id (PK)                        │
│ username (UNIQUE)                   │
│ email                               │
│ password_hash                       │
│ realname                            │
│ role_id (FK → role)                 │
│ salt                                │
│ created_at                          │
│ updated_at                          │
└──────────────────┬──────────────────┘
                   │
      ┌────────────┴───────────────┐
      │                            │
      ▼                            ▼
┌──────────────┐          ┌────────────────┐
│   role       │          │  project_members│
├──────────────┤          ├────────────────┤
│ role_id (PK) │          │ id (PK)        │
│ role_name    │          │ project_id (FK)│
│ description  │          │ user_id (FK)   │
└──────────────┘          │ role_id (FK)   │
                          └────────────────┘
                                 │
                                 ▼
                          ┌────────────────┐
                          │   projects     │
                          ├────────────────┤
                          │ project_id(PK) │
                          │ name           │
                          │ description    │
                          │ public         │
                          │ created_by(FK) │
                          │ created_at     │
                          └────┬───────────┘
                               │
                ┌──────────────┴──────────────┐
                │                             │
                ▼                             ▼
        ┌───────────────┐          ┌─────────────────┐
        │ repositories  │          │ artifacts       │
        ├───────────────┤          ├─────────────────┤
        │ repo_id (PK)  │          │ artifact_id (PK)│
        │ project_id(FK)│          │ repo_id (FK)    │
        │ name          │          │ type            │
        │ description   │          │ digest          │
        │ pull_count    │          │ url             │
        │ created_at    │          │ created_at      │
        └───────────────┘          └────────┬────────┘
                                           │
                ┌──────────────────────────┴──────────┬────────┐
                │                                     │        │
                ▼                                     ▼        ▼
        ┌──────────────────┐            ┌──────────────┐  ┌─────────────┐
        │  artifact_blob   │            │  scan_result │  │ artifact_tag│
        ├──────────────────┤            ├──────────────┤  ├─────────────┤
        │ id (PK)          │            │ id (PK)      │  │ id (PK)     │
        │ artifact_id (FK) │            │ artifact_id  │  │ artifact_id │
        │ blob_digest      │            │ (FK)         │  │             │
        │ size_bytes       │            │ scanner_name │  │ tag_name    │
        │ media_type       │            │ status       │  │ pushed_time │
        └──────────────────┘            │ report_id    │  └─────────────┘
                                        │ created_at   │
                                        └──────────────┘
```

---

## Key Controller Interactions

### **How Controllers Work Together**

```
User Request: PUT /api/v2/projects/{project_id}/repositories/{repo_name}/artifacts/{digest}/immutable

┌─────────────────────────────────────────────────────────┐
│ Middleware Chain (in src/core/middlewares/)             │
├─────────────────────────────────────────────────────────┤
│ 1. TLS Middleware                                       │
│    └─ Verify HTTPS connection                          │
│                                                          │
│ 2. Auth Middleware                                      │
│    └─ Extract user from session/token                  │
│    └─ IF no valid auth: return 401 Unauthorized        │
│                                                          │
│ 3. RBAC Middleware                                      │
│    └─ Check user.role has "write" permission on project│
│    └─ IF no permission: return 403 Forbidden           │
│    └─ IF permission: continue                          │
│                                                          │
│ 4. Logger Middleware                                    │
│    └─ Log request: method, path, user, IP              │
└────────────────┬───────────────────────────────────────┘
                 │ (If passes all)
                 ▼
┌──────────────────────────────────────────────────────────┐
│ Route Handler (API Controller)                          │
│ immutable/controller.go → Handler:                      │
│                                                          │
│ func (h *handler) UpdateImmutableRule(...) {            │
│   1. Parse URL params: project_id, repo, digest        │
│                                                          │
│   2. Validate request:                                 │
│      ├─ Check project exists                           │
│      ├─ Check artifact exists                          │
│      └─ Check new tag value is valid                   │
│                                                          │
│   3. Call service layer:                               │
│      └─ manager.UpdateImmutableRule(...)               │
└────────────────┬───────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────────────┐
│ Service Layer (Business Logic)                          │
│ immutable/manager.go → UpdateImmutableRule():           │
│                                                          │
│ func (m *manager) UpdateImmutableRule(...) {            │
│   1. Check immutable rules engine                       │
│      └─ Does this tag match any immutable patterns?    │
│                                                          │
│   2. If matches immutable rule:                        │
│      └─ Return error: "tag is immutable"               │
│                                                          │
│   3. If doesn't match:                                 │
│      ├─ Call DAO layer                                 │
│      └─ dao.UpdateImmutableRule(...)                   │
│                                                          │
│   4. Event trigger:                                    │
│      └─ eventservice.Publish("immutable.updated", ...) │
│                                                          │
│   5. Return success/error                              │
│ }                                                        │
└────────────────┬───────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────────────┐
│ DAO Layer (Data Access)                                │
│ common/dao/immutable.go → UpdateImmutableRule():       │
│                                                          │
│ func UpdateImmutableRule(...) {                        │
│   Execute SQL:                                         │
│   UPDATE immutable_rule                               │
│   SET tag_pattern = $1, created_time = NOW()          │
│   WHERE artifact_id = $2                              │
│ }                                                        │
└────────────────┬───────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────────────┐
│ Database (PostgreSQL)                                   │
│                                                          │
│ immutable_rule table updated:                          │
│ ├─ artifact_id: 123                                    │
│ ├─ tag_pattern: "release-*"                           │
│ ├─ disabled: false                                     │
│ ├─ created_time: 2024-01-15 10:30:00                  │
│ └─ updated_time: 2024-01-15 11:45:00                  │
└────────────────┬───────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────────────┐
│ Event System (Async Notifications)                      │
│                                                          │
│ Event published: "immutable.updated"                    │
│ Subscribers (event/handler/):                          │
│ ├─ audit_handler      → Log to audit table            │
│ ├─ webhook_handler    → Send webhook notification     │
│ ├─ notification_handler → Internal notifications      │
│ └─ metrics_handler    → Update metrics                │
└────────────────┬───────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────────────┐
│ Response Back to Client                                │
│                                                          │
│ HTTP 200 OK                                            │
│ Content-Type: application/json                         │
│ {                                                       │
│   "immutable_rule_id": 456,                            │
│   "artifact_id": 123,                                  │
│   "tag_pattern": "release-*",                          │
│   "disabled": false,                                   │
│   "created_time": "2024-01-15T10:30:00Z",            │
│   "updated_time": "2024-01-15T11:45:00Z"             │
│ }                                                       │
└───────────────────────────────────────────────────────────┘
```

---

## Package Organization Pattern

Every major feature follows this pattern:

```
pkg/
├── <feature>/
│   ├── models.go           # Data structures
│   ├── dao.go              # Database access (get, create, update, delete)
│   ├── manager.go          # Business logic (rules, workflows)
│   ├── handler.go          # HTTP handlers (API endpoints) [if used]
│   ├── controller.go       # API controller (in src/controller/...) 
│   ├── <feature>_test.go   # Unit tests
│   └── README.md           # Documentation

src/
├── controller/
│   └── <feature>/
│       ├── controller.go   # HTTP API handlers
│       └── <feature>_test.go
```

**Example**: Image Retention Feature

```
pkg/retention/
├── models.go         # RetentionPolicy, RetentionTask structs
├── dao.go            # Create, update, get, delete policies
├── manager.go        # Cron scheduling, execute retention logic
├── scheduler.go      # Retention task scheduler
└── retention_test.go

src/controller/retention/
├── controller.go     # API handlers for /api/v2/retentions/*
└── controller_test.go
```

---

## Critical File Locations Reference

| Feature | Key Files |
|---------|-----------|
| **API Routes** | `src/core/api/routes.go` |
| **Middleware** | `src/core/middlewares/` |
| **Auth** | `src/core/auth/`, `src/pkg/user/` |
| **RBAC** | `src/common/rbac/`, `src/pkg/permission/` |
| **Artifacts** | `src/pkg/artifact/`, `src/controller/artifact/` |
| **Scanning** | `src/pkg/scan/`, `src/pkg/scanner/` |
| **Replication** | `src/pkg/replication/`, `src/controller/replication/` |
| **Job Service** | `src/jobservice/` |
| **Registry** | `src/controller/registry/` |
| **Config** | `src/common/config/`, `make/harbor.yml.tmpl` |
| **Database** | `src/common/dao/`, `src/migration/` |
| **Portal** | `src/portal/src/app/` |
| **Tests** | `tests/apitests/` (Python), `tests/robot-cases/` (Robot FW) |

---

## Summary

This document showed:
1. **4 Major Request Flows**: Push, Pull, Replication, Login
2. **Database Relationships**: How tables connect
3. **Controller Interactions**: How layers work together
4. **Package Organization**: Consistent pattern across features
5. **Critical File Locations**: Where to find code for each feature

With this understanding, you can:
- Trace any feature end-to-end
- Understand request handling flow
- Know where to modify code for changes
- Understand async job processing
- See how events and notifications work
