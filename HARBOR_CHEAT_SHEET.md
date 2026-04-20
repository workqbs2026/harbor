# Harbor - Quick Reference Cheat Sheet

## High-Level Architecture (30 seconds)

```
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│   Portal    │ │   Docker    │ │  REST API   │
│  (Angular)  │ │    CLI      │ │   Client    │
└──────┬──────┘ └──────┬──────┘ └──────┬──────┘
       │                │              │
       └────────────────┼──────────────┘
                        ▼
            ┌───────────────────────┐
            │  NGINX (Entry point)  │
            │  :443 (HTTPS/TLS)     │
            └───────────┬───────────┘
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
    CORE API       REGISTRY         REGISTRY
    (localhost:    (localhost:      CONTROLLER
    8080)          5000)            (GC, etc)
        │               │               │
        │           ┌───┴───────────────┘
        │           │ (Store images)
        │           ▼
        │       ┌──────────────┐
        └──────►│  PostgreSQL  │ (Metadata DB)
                │  :5432       │
                └──────────────┘

        ┌─────────────────────────────┐
        │  JOB SERVICE (Background)   │
        │  Uses Redis queue           │
        │  • Replication              │
        │  • Scanning                 │
        │  • Garbage Collection       │
        │  • Webhooks                 │
        └─────────────────────────────┘
```

---

## Core Components Matrix

| Component | Port | Language | Purpose |
|-----------|------|----------|---------|
| **NGINX** | 443, 80 | Conf | Reverse proxy, TLS termination |
| **Core API** | 8080 | Go | Main API server (users, projects, policies) |
| **Registry** | 5000 | Go | Pull/push container images |
| **Registry CTL** | (via Core) | Go | Garbage collection, maintenance |
| **Job Service** | 8888 | Go | Background async jobs |
| **PostgreSQL** | 5432 | - | Metadata storage |
| **Redis** | 6379 | - | Job queue, caching |
| **Portal** | 80 | Angular | Web UI |

---

## Request Path Examples

### Push Image
```
Docker CLI
  ↓
NGINX :443
  ↓
Registry :5000 (Check auth with Core :8080)
  ↓
Blob Storage (upload layers)
  ↓
PostgreSQL (store metadata)
  ↓
Job Service (trigger scan if enabled)
```

### Get Project Info
```
Portal / API Client
  ↓
NGINX :443
  ↓
Core API :8080
  ├─ Check auth (session/token)
  ├─ Check RBAC (user role + resource)
  ├─ Query PostgreSQL
  └─ Return JSON
```

### Replication Sync
```
Cron trigger (scheduled)
  ↓
Core API schedules job
  ↓
Job submitted to Redis queue
  ↓
Job Worker (in Job Service)
  ├─ Connect to source registry
  ├─ Pull image metadata
  ├─ Check if exists on dest
  ├─ If not: copy image + layers
  └─ Update DB with status
```

---

## Folder Map (Where to Find Things)

```
Finding API Endpoints?
  → src/core/api/routes.go OR src/controller/<domain>/controller.go

Need business logic for a feature?
  → src/pkg/<feature>/manager.go

Database access for a feature?
  → src/pkg/<feature>/dao.go

Want to modify UI?
  → src/portal/src/app/<feature>/

Adding new background job type?
  → src/jobservice/job/impl/<jobname>/

Configuration options?
  → make/harbor.yml.tmpl

Add database migration?
  → src/migration/versions/<version>/

Import/auth integration?
  → src/core/auth/<method>/

Access control rules?
  → src/pkg/permission/ or src/common/rbac/

Scanning/vulnerability?
  → src/pkg/scan/, src/pkg/scanner/

Replication logic?
  → src/pkg/replication/

Testing?
  → tests/apitests/ (Python) or tests/robot-cases/ (Robot Framework)
```

---

## Key Domain Controllers (34 Total)

```
Artifact Management       | User & Auth           | Security
─ artifact               │ ─ user                │ ─ scan
─ tag                    │ ─ member              │ ─ scanner
─ repository             │ ─ usergroup           │ ─ securityhub
─ blob                   │ ─ robot               │
─ icon                   │ ─ ldap                │ Policy & Rules
                         │ ─ webhook             │ ─ immutable
Project Management       │                       │ ─ retention
─ project                │ Operations            │ ─ quota
                         │ ─ task                │ ─ project (policies)
Replication & Sync       │ ─ jobservice          │
─ replication            │ ─ jobmonitor          │ Infrastructure
─ registry               │ ─ health              │ ─ config
─ proxy (cache)          │ ─ systeminfo          │ ─ systemartifact
─ p2p                    │ ─ event               │ ─ purge
                         │ ─ gc                  │ ─ registry (control)
```

---

## Common Code Patterns

### Pattern 1: API Handler
```go
func (h *handler) GetItem(w http.ResponseWriter, r *http.Request) {
    // 1. Extract & validate input
    id := mux.Vars(r)["id"]
    
    // 2. RBAC check
    rbacCtl.Enforce(user, resource, "read")
    
    // 3. Call service
    item, err := h.manager.Get(ctx, id)
    
    // 4. Return response
    httputil.SendJSONData(w, item)
}
```

### Pattern 2: Business Logic
```go
func (m *manager) Create(ctx context.Context, item *Model) error {
    // 1. Validate
    if err := item.Validate(); err != nil {
        return err
    }
    
    // 2. Database operation
    if err := m.dao.Create(ctx, item); err != nil {
        return err
    }
    
    // 3. Event publish
    m.eventService.Publish(ctx, "item.created", item)
    
    return nil
}
```

### Pattern 3: Query with Pagination
```go
func (m *manager) List(ctx context.Context, query *q.Query) ([]*Model, error) {
    // Query builder handles: filters, sorting, pagination
    return m.dao.List(ctx, query)
}
```

---

## Data Models (Core Tables)

```
users
  ├─ user_id, username, password_hash, email, role_id

projects
  ├─ project_id, name, public, owner_id

repositories  
  ├─ repo_id, project_id, name, pull_count

artifacts
  ├─ artifact_id, repo_id, type, digest, size

artifact_blob
  ├─ blob_id, artifact_id, digest (layer reference)

scan_results
  ├─ scan_id, artifact_id, scanner_name, vulnerabilities

robot_accounts
  ├─ robot_id, project_id, name, secret, permissions

replication_rules
  ├─ rule_id, src_registry, dest_registry, filters

webhook_jobs
  ├─ job_id, webhook_id, status, result

project_members
  ├─ member_id, project_id, user_id, role_id
```

---

## Adding a Feature Checklist

```
□ Create pkg/<feature>/models.go
└─ Data structures

□ Create pkg/<feature>/dao.go
└─ Database operations

□ Create pkg/<feature>/manager.go
└─ Business logic & validation

□ Create controller/<feature>/controller.go
└─ HTTP handlers

□ Register routes in core/api/routes.go
└─ Map endpoint to handler

□ Add RBAC checks
└─ Verify user permission

□ Create migration in src/migration/versions/
└─ Database schema changes

□ Update api/v2.0/swagger.yaml
└─ API documentation

□ Add pkg/<feature>/<feature>_test.go
└─ Unit tests

□ Test with curl/Postman
└─ Manual API testing

□ Add event publishing if needed
└─ Integrate with event system

□ Update make/harbor.yml.tmpl
└─ Add config options if needed

□ Create UI in portal/src/app/
└─ Web interface (if customer-facing)
```

---

## Compilation & Deployment

### Local Build
```bash
cd harbor
make install          # Compile + build Docker images + docker-compose up
# or
make compile          # Just compile binaries
make build            # Just build Docker images
```

### What Gets Built
```
Binaries Created:
  • src/core/harbor     (API server executable)
  • src/jobservice/jobservice  (Job processor executable)

Docker Images:
  • goharbor/harbor-core:latest
  • goharbor/harbor-db:latest
  • goharbor/harbor-registry:latest
  • goharbor/harbor-registryctl:latest
  • goharbor/harbor-jobservice:latest
  • goharbor/harbor-portal:latest
  • goharbor/nginx:latest
  • goharbor/redis:latest
```

---

## Environment Setup

### Start Development Harbor
```bash
docker-compose up -d

# Default credentials
# URL: http://localhost (or https://localhost if TLS enabled)
# User: admin
# Password: Harbor12345
```

### Access Points
```
Web Portal:    http://localhost:80 (or https:443)
API:           http://localhost:8080/api/v2/
Registry:      http://localhost:5000/v2/
Documentation: http://localhost:8080/api/v2/swagger.html
```

---

## API Quick Reference

### Authentication
```bash
# Login and get token/session
curl -X POST http://localhost:8080/api/v2/users/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"Harbor12345"}'
```

### Projects
```bash
# List projects
curl http://localhost:8080/api/v2/projects --user admin:Harbor12345

# Create project
curl -X POST http://localhost:8080/api/v2/projects \
  --user admin:Harbor12345 \
  -H "Content-Type: application/json" \
  -d '{"project_name":"myproject","public":false}'
```

### Repositories
```bash
# List repositories in project
curl http://localhost:8080/api/v2/repositories?project_name=myproject \
  --user admin:Harbor12345

# Get repository details
curl http://localhost:8080/api/v2/repositories/myproject/myrepo \
  --user admin:Harbor12345
```

### Artifacts/Images
```bash
# List artifacts in repository
curl "http://localhost:8080/api/v2/repositories/myproject/myrepo/artifacts" \
  --user admin:Harbor12345

# Get artifact details  
curl "http://localhost:8080/api/v2/repositories/myproject/myrepo/artifacts/sha256:xxxxx" \
  --user admin:Harbor12345
```

### Scanning
```bash
# Trigger scan
curl -X POST "http://localhost:8080/api/v2/repositories/myproject/myrepo/artifacts/sha256:xxxxx/scan" \
  --user admin:Harbor12345

# Get scan result
curl "http://localhost:8080/api/v2/repositories/myproject/myrepo/artifacts/sha256:xxxxx/scan/latest" \
  --user admin:Harbor12345
```

---

## Debugging Workflow

```
Problem: API endpoint returns 500
┌─► Check core logs: docker-compose logs core
└─► Check PostgreSQL: docker-compose exec postgresql psql -U postgres -d registry
    └─ Check tables and data

Problem: Image push fails
┌─► Check Registry logs: docker-compose logs registry
├─► Check blob storage: docker-compose logs registry
└─► Check auth: Verify credentials and RBAC

Problem: Job not executing
┌─► Check Job Service logs: docker-compose logs jobservice
├─► Check Redis: docker-compose exec redis redis-cli
│   └─ LLEN replication (queue length)
│   └─ LPOP replication (peek at job)
└─► Check database: replication_executions table

Problem: Portal not responsive
┌─► Check Portal logs: docker-compose logs portal
├─► Check NGINX logs: docker-compose logs nginx
└─► Check API connectivity: curl http://localhost:8080/api/v2/
```

---

## File Structure at a Glance

```
harbor/
├── make/photon/          ← Docker image definitions
├── src/
│   ├── cmd/              ← CLI tools & migrations
│   ├── common/           ← Legacy shared code
│   ├── controller/       ← API handlers (34 domains)
│   ├── core/
│   │   ├── main.go       ← Entry point
│   │   ├── api/          ← Routes & handlers
│   │   └── auth/         ← Auth providers
│   ├── lib/              ← Utility library
│   ├── migration/        ← DB migrations
│   ├── pkg/              ← Core packages (38 domains)
│   ├── portal/           ← Angular UI
│   ├── jobservice/       ← Job processor
│   └── registryctl/      ← Registry control
├── tests/
│   ├── apitests/         ← Python API tests
│   └── robot-cases/      ← Robot Framework tests
├── api/v2.0/swagger.yaml ← API specification
└── Makefile              ← Build commands
```

---

## Key Takeaways

1. **Always follow layered architecture**: Controller → Manager → DAO → DB
2. **Use context.Context**: For cancellation and request-scoped values
3. **RBAC check first**: Before any business logic
4. **Return meaningful errors**: Help with debugging
5. **Test your code**: Unit tests + API tests
6. **Document changes**: Update Swagger + comments
7. **Use middleware**: Don't repeat auth/logging code
8. **Follow patterns**: Consistent with rest of codebase
9. **Check events**: When data changes, publish events
10. **Remember async**: Use Job Service for long operations

---

This cheat sheet should help you quickly understand Harbor's layout and start contributing!
