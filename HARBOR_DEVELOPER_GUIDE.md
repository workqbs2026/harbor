# Harbor - Developer's Quick Reference Guide

## Getting Around the Codebase

### Project Layout Summary
```
harbor/                          # Root directory
├── .github/workflows/            # CI/CD pipelines
├── api/v2.0/swagger.yaml        # REST API specification
├── contrib/                      # Community scripts
├── docs/                         # Documentation
├── make/                         # Build & Docker configs
│   └── photon/                   # Docker image definitions
├── src/                          # Main source code
│   ├── cmd/                      # CLI tools
│   ├── common/                   # Shared utilities (legacy)
│   ├── controller/               # Business logic (34 domains)
│   ├── core/                     # API service entry point
│   ├── jobservice/               # Background job processor
│   ├── lib/                      # Library code (mirrors common/)
│   ├── migration/                # Database migrations
│   ├── pkg/                      # Reusable packages (38 domains)
│   ├── portal/                   # Web UI (Angular)
│   ├── registryctl/              # Registry control service
│   └── go.mod                    # Go module definition
├── tests/                        # Test suite
├── tools/                        # Build tools
├── Makefile                      # Build commands
├── docker-compose.yml            # Local dev setup
├── VERSION                       # Current version
└── README.md                     # Project docs
```

---

## How to Build & Run Harbor

### Quick Start (Development)

```bash
cd harbor

# Build everything (compile + docker images)
make install

# Just compile code (no Docker)
make compile

# Just build Docker images
make build

# Start Harbor with docker-compose
docker-compose up -d

# Stop Harbor
docker-compose down

# View logs
docker-compose logs -f core

# Clean everything
make clean
```

### Build Individual Services

```bash
# Compile Core API only
make compile_core

# Compile Job Service only
make compile_jobservice

# Build specific Docker image
make build VERSIONTAG=v2.0.0
```

---

## Making Changes - Step-by-Step Examples

### Example 1: Adding a New API Endpoint

**Goal**: Add endpoint `GET /api/v2/myfeature/{id}` to retrieve a feature

#### Step 1: Create the Service Package
```
src/pkg/myfeature/
├── models.go         # Define MyFeature struct
├── dao.go            # Database access functions
├── manager.go        # Business logic
└── myfeature_test.go # Tests
```

**File: `src/pkg/myfeature/models.go`**
```go
package myfeature

type MyFeature struct {
    ID          int    `json:"id"`
    Name        string `json:"name"`
    Description string `json:"description"`
}
```

**File: `src/pkg/myfeature/dao.go`**
```go
package myfeature

import "database/sql"

func GetFeature(id int) (*MyFeature, error) {
    // Database query
    var feature MyFeature
    err := db.QueryRow("SELECT id, name, description FROM myfeature WHERE id = $1", id).
        Scan(&feature.ID, &feature.Name, &feature.Description)
    if err != nil {
        return nil, err
    }
    return &feature, nil
}
```

#### Step 2: Create the API Controller
**File: `src/controller/myfeature/controller.go`**
```go
package myfeature

import (
    "net/http"
    "strconv"
    "github.com/goharbor/harbor/src/pkg/myfeature"
)

type handler struct {
    manager myfeature.Manager
}

// GetFeature handles GET /api/v2/myfeature/{id}
func (h *handler) GetFeature(w http.ResponseWriter, r *http.Request) {
    // Extract ID from URL
    id := mux.Vars(r)["id"]
    featureID, err := strconv.Atoi(id)
    if err != nil {
        httputil.SendError(w, http.StatusBadRequest, "invalid id")
        return
    }
    
    // Call service layer
    feature, err := h.manager.GetFeature(featureID)
    if err != nil {
        httputil.SendInternalServerError(w)
        return
    }
    
    // Return JSON response
    httputil.SendJSONData(w, feature)
}
```

#### Step 3: Register the Route
**File: `src/core/api/routes.go`** (or similar)
```go
// Add to route registration
router.HandleFunc("/api/v2/myfeature/{id}", handler.GetFeature).Methods("GET")
```

#### Step 4: Add Middleware for Authorization
```go
// In controller handler, add RBAC check
rbacCtl, _ := rbac.NewController()
isAllowed, _ := rbacCtl.UserHasPermission(user, resource, "read")
if !isAllowed {
    httputil.SendForbidden(w)
    return
}
```

#### Step 5: Update Swagger API Spec
**File: `api/v2.0/swagger.yaml`** (add endpoint definition)
```yaml
/myfeature/{id}:
  get:
    summary: Get a feature by ID
    parameters:
      - name: id
        in: path
        required: true
        type: integer
    responses:
      200:
        description: Feature found
        schema:
          $ref: '#/definitions/MyFeature'
      404:
        description: Feature not found

definitions:
  MyFeature:
    type: object
    properties:
      id:
        type: integer
      name:
        type: string
      description:
        type: string
```

#### Step 6: Test the Endpoint
```bash
# Build
make compile

# Start Harbor
docker-compose up -d

# Test
curl -X GET http://localhost:8080/api/v2/myfeature/1 \
  -H "Authorization: Bearer <token>"
```

---

### Example 2: Adding a New Background Job Type

**Goal**: Create a custom async job that runs garbage collection

#### Step 1: Define the Job Type
**File: `src/jobservice/job/sample.go`**
```go
package job

const Sample = "SAMPLE_JOB"

type SampleJobData struct {
    Param1 string `json:"param1"`
    Param2 int    `json:"param2"`
}
```

#### Step 2: Create the Job Handler
**File: `src/jobservice/job/impl/sample/handler.go`**
```go
package sample

import (
    "context"
    "github.com/goharbor/harbor/src/jobservice/job"
)

type Handler struct{}

// MaxFails returns max retry count
func (h *Handler) MaxFails() uint {
    return 3
}

// ShouldRetry determines if job should retry on failure
func (h *Handler) ShouldRetry() bool {
    return true
}

// Validate validates job data
func (h *Handler) Validate(data job.Parameters) error {
    // Check job data is valid
    return nil
}

// Execute runs the job
func (h *Handler) Execute(ctx context.Context, params job.Parameters) error {
    // Cast params
    jobData := params.(job.SampleJobData)
    
    // Do work
    logger.Info("Processing job with param1:", jobData.Param1)
    
    // Long-running operation
    // ...
    
    return nil
}
```

#### Step 3: Register the Job Handler
**File: `src/jobservice/job/impl/sample/init.go`**
```go
package sample

import (
    "github.com/goharbor/harbor/src/jobservice/job"
)

func init() {
    // Register handler for job type
    job.RegisterJobType(job.Sample, Handler{})
}
```

#### Step 4: Submit Job from Core Service
**File: `src/controller/myfeature/controller.go`**
```go
import "github.com/goharbor/harbor/src/jobservice/job"

func (h *handler) TriggerSampleJob(w http.ResponseWriter, r *http.Request) {
    // Create job
    jobData := job.SampleJobData{
        Param1: "value1",
        Param2: 42,
    }
    
    // Submit to job service
    jobID, err := h.jobMgr.SubmitJob(&job.RequestBody{
        Job: job.Sample,
        Extra: jobData,
    })
    
    if err != nil {
        httputil.SendInternalServerError(w)
        return
    }
    
    httputil.SendJSONData(w, map[string]interface{}{
        "job_id": jobID,
    })
}
```

#### Step 5: Monitor Job Progress
```go
// Check job status
jobStatus, _ := h.jobMgr.GetJobStatus(jobID)
// Returns: pending, running, success, error, etc.
```

---

### Example 3: Adding Database Migration

**Goal**: Add a new table `my_features`

#### Step 1: Create Migration Files
**File: `src/migration/versions/2_17_0/001_create_myfeature_table.sql`** (PostgreSQL)
```sql
-- Create new table
CREATE TABLE my_features (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL UNIQUE,
    description TEXT,
    created_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Add index
CREATE INDEX idx_myfeature_name ON my_features(name);

-- Add comment
COMMENT ON TABLE my_features IS 'Harbor custom feature storage';
```

#### Step 2: Register Migration
**File: `src/migration/versions/2_17_0/init.go`**
```go
package v2_17_0

import (
    "github.com/goharbor/harbor/src/migration"
)

func init() {
    migration.Register(2_17_0, []string{
        "001_create_myfeature_table.sql",
    })
}
```

#### Step 3: Run Migrations
```bash
# Automatic during Harbor startup
docker-compose up -d core

# Or manually
./src/cmd/standalone-db-migrator
```

---

## Common Development Tasks

### Adding a New Configuration Option

1. **Edit template**: `make/harbor.yml.tmpl`
   ```yaml
   # In appropriate section:
   myfeature:
     enabled: false
     setting1: value
   ```

2. **Parse in code**: `src/common/config/configure.go`
   ```go
   // Load config value
   myFeatureEnabled := config.GetBoolValue("myfeature.enabled")
   ```

3. **Use in service**:
   ```go
   if myFeatureEnabled {
       // Enable feature
   }
   ```

### Adding Event/Webhook Support

1. **Define event type**: `src/common/event/event.go`
   ```go
   const (
       EventTypeMyFeatureCreated = "myfeature.created"
       EventTypeMyFeatureDeleted = "myfeature.deleted"
   )
   ```

2. **Publish event**: In business logic
   ```go
   eventService.Publish(ctx, EventTypeMyFeatureCreated, data)
   ```

3. **Add handler**: `src/controller/event/handler/`
   ```go
   type MyFeatureHandler struct{}
   
   func (h *MyFeatureHandler) Handle(ctx context.Context, event *event.Event) error {
       // Process event
   }
   ```

4. **Send webhook**: Webhook service automatically sends to registered endpoints

### Testing Your Changes

```bash
# Unit tests
go test ./src/pkg/myfeature/...

# API tests
cd tests/apitests
python3 -m pytest test_myfeature.py

# Integration tests
cd tests/
bash integration.sh

# Manual testing
curl -X GET http://localhost:8080/api/v2/myfeature/1 \
  -H "Content-Type: application/json" \
  --user admin:Harbor12345
```

---

## Key Design Patterns

### **1. Layered Architecture**
```
HTTP Request
    ↓
API Controller (src/controller/)
    ↓
Manager/Service (src/pkg/)
    ↓
DAO/Persistence (src/pkg/ or src/common/dao/)
    ↓
Database
```

### **2. Dependency Injection**
- Controllers receive managers via constructor
- Managers receive DAOs via constructor
- Enables testing with mocks

### **3. Interface-Based Design**
```go
type Manager interface {
    Create(ctx context.Context, ...) error
    Update(ctx context.Context, ...) error
    Delete(ctx context.Context, ...) error
    Get(ctx context.Context, ...) (*Model, error)
    List(ctx context.Context, ...) ([]*Model, error)
}
```

### **4. Context Usage**
- Always pass `context.Context` for cancellation & timeouts
- Use context for request-scoped values (user, request ID, etc.)

### **5. Error Handling**
```go
// Return specific errors
if err != nil {
    // Log error
    logger.Error(err)
    // Return appropriate HTTP status
    return harbor.NewError(http.StatusInternalServerError, err.Error())
}
```

---

## Debugging Tips

### View Logs
```bash
# Core service
docker-compose logs -f core

# Job service
docker-compose logs -f jobservice

# Registry
docker-compose logs -f registry

# All services
docker-compose logs -f
```

### Enable Debug Logging
```bash
# Edit core service environment
# In docker-compose.yml or harbor.yml
# Set log level: debug
```

### Database Inspection
```bash
# Connect to PostgreSQL
docker-compose exec postgresql psql -U postgres -d registry

# View table
SELECT * FROM artifacts LIMIT 10;

# Check migrations applied
SELECT * FROM schema_migrations;
```

### Test API Endpoints
```bash
# Get auth token
curl -X POST http://localhost:8080/api/v2/users/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"Harbor12345"}'

# Use token
curl -X GET http://localhost:8080/api/v2/projects \
  -H "Authorization: Bearer <token>"

# Or use basic auth
curl -X GET http://localhost:8080/api/v2/projects \
  --user admin:Harbor12345
```

---

## Important Files to Know

| Task | File |
|------|------|
| Add API endpoint | `src/controller/<domain>/controller.go` |
| Add business logic | `src/pkg/<domain>/manager.go` |
| Add database table | `src/migration/versions/<version>/*.sql` |
| Add API route | `src/core/api/routes.go` |
| Configure service | `make/harbor.yml.tmpl` |
| Define models | `src/pkg/<domain>/models.go` |
| Database access | `src/pkg/<domain>/dao.go` or `src/common/dao/` |
| Authentication | `src/core/auth/` |
| Authorization (RBAC) | `src/pkg/permission/` |
| UI Component | `src/portal/src/app/` |
| Job type | `src/jobservice/job/impl/<jobname>/` |
| Event handler | `src/controller/event/handler/` |

---

## Code Style & Conventions

### Go Code
- Use `fmt` to format code: `gofmt -w .`
- Use `golangci-lint` for linting
- Follow CamelCase for exported names
- Use meaningful variable names
- Add doc comments on exported functions

### File Organization
- One domain per directory
- Group related functionality in single file if small
- Split into multiple files if domain is complex:
  - `models.go` - Data structures
  - `dao.go` - Database operations
  - `manager.go` - Business logic
  - `handler.go` - HTTP handlers (if applicable)
  - Tests in `*_test.go`

### Comments & Documentation
- Add doc comments for all exported types/functions
- Add comments for non-obvious logic
- Update README in feature directory

---

## Performance Considerations

1. **Database Queries**: Use indexes, avoid N+1 queries
2. **Caching**: Use Redis for frequently accessed data
3. **Batch Operations**: Group updates/deletes when possible
4. **Async Processing**: Use Job Service for long-running operations
5. **Pagination**: Implement for large result sets
6. **Connection Pooling**: Reuse database connections

---

## Security Best Practices

1. **Always RBAC check**: Verify user has permission before action
2. **SQL Injection**: Use prepared statements with parameters
3. **Input Validation**: Validate all user input
4. **Secret Management**: Don't hardcode secrets, use config
5. **Audit Logging**: Log all administrative actions
6. **HTTPS**: Always require TLS in production

---

## Checklists

### When Adding New Feature
- [ ] Create service package in `src/pkg/`
- [ ] Create controller in `src/controller/`
- [ ] Add API routes in `src/core/api/routes.go`
- [ ] Create database migrations if needed
- [ ] Add RBAC checks for authorization
- [ ] Update Swagger spec in `api/v2.0/swagger.yaml`
- [ ] Add unit tests
- [ ] Update configuration template (`make/harbor.yml.tmpl`)
- [ ] Add event publishers/handlers if needed
- [ ] Test with API client (curl, Postman)
- [ ] Build and test with `docker-compose`

### When Modifying Existing Feature
- [ ] Understand current flow (trace code path)
- [ ] Check for cascading impacts
- [ ] Update tests if behavior changed
- [ ] Create database migration if schema changed
- [ ] Update API documentation
- [ ] Test backward compatibility
- [ ] Check event impacts

### Before Committing Code
- [ ] Code compiles without errors
- [ ] Tests pass locally
- [ ] No hardcoded secrets
- [ ] Comments are clear
- [ ] Code follows project style
- [ ] No debug statements left in code

---

This guide should help you navigate and modify Harbor effectively!
