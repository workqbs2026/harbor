# Harbor - Complete Go Methodologies, Patterns, and Concurrency Guide

## Table of Contents
1. [Go Project Structure & Imports](#go-project-structure--imports)
2. [Import Patterns & Module Organization](#import-patterns--module-organization)
3. [Core Go Methodologies Used](#core-go-methodologies-used)
4. [Go Concurrency Features](#go-concurrency-features)
5. [Design Patterns in Harbor](#design-patterns-in-harbor)
6. [Error Handling Patterns](#error-handling-patterns)
7. [Context Usage Patterns](#context-usage-patterns)
8. [Interface-Based Design](#interface-based-design)
9. [Dependency Injection Patterns](#dependency-injection-patterns)

---

## Go Project Structure & Imports

### Module Organization

```
src/
├── go.mod                    # Go module definition (github.com/goharbor/harbor/src)
├── go.sum                    # Dependency checksums
│
├── lib/                      # Core utility library (reusable across services)
│   ├── cache/               # Caching abstractions (memory, Redis)
│   ├── config/              # Configuration management
│   ├── encrypt/             # Encryption utilities
│   ├── errors/              # Error handling
│   ├── gtask/               # Generic task pool (concurrency)
│   ├── http/                # HTTP utilities
│   ├── log/                 # Logging framework
│   ├── metric/              # Metrics collection
│   ├── orm/                 # ORM utilities
│   ├── redis/               # Redis client wrappers
│   ├── trace/               # Distributed tracing
│   └── worker_pool.go       # Worker pool implementation
│
├── pkg/                      # Reusable packages (domain-specific)
│   ├── artifact/            # Artifact operations
│   ├── scan/                # Scanning operations
│   ├── replication/         # Replication logic
│   ├── user/                # User management
│   ├── permission/          # RBAC & permissions
│   ├── registry/            # Registry integration
│   ├── notifier/            # Notification system
│   ├── oidc/                # OIDC operations
│   └── ...                  # 38 total domain packages
│
├── controller/              # Business logic controllers (per domain)
│   ├── artifact/            # Artifact controller
│   ├── scan/                # Scan controller
│   ├── health/              # Health check controller
│   ├── project/             # Project controller
│   └── ...                  # 34 total controllers
│
├── common/                  # Legacy shared utilities
│   ├── api/                 # Base API structures
│   ├── config/              # Config management (legacy)
│   ├── dao/                 # Database access (legacy)
│   └── ...
│
├── core/                    # Core API service
│   ├── main.go             # Entry point
│   ├── api/                # API routes & handlers
│   ├── auth/               # Authentication plugins
│   ├── middlewares/        # HTTP middlewares
│   └── service/            # Business services
│
├── jobservice/             # Background job processor
│   ├── main.go
│   ├── api/                # Job REST API
│   ├── job/                # Job type definitions
│   └── worker/             # Worker management
│
└── migration/              # Database migrations
    └── versions/           # Migration versioned files
```

### Go Module Path Structure

```
Import Pattern: github.com/goharbor/harbor/src/<package>

Examples:
  github.com/goharbor/harbor/src/lib/cache         # Utility library
  github.com/goharbor/harbor/src/pkg/artifact      # Domain package
  github.com/goharbor/harbor/src/controller/scan   # Controller
  github.com/goharbor/harbor/src/core/api          # Core service
  github.com/goharbor/harbor/src/jobservice        # Job service
```

---

## Import Patterns & Module Organization

### 1. Standard Package Import Pattern

```go
// Location: src/core/main.go
// Shows the standard import organization used throughout Harbor

import (
	"context"           // Standard library
	"flag"
	"fmt"
	"net/http"
	"os"
	"os/signal"
	"strings"
	"syscall"
	"time"

	"github.com/beego/beego/v2/server/web"  // Third-party frameworks
	"github.com/pkg/errors"

	// Internal imports organized by layer
	"github.com/goharbor/harbor/src/common"     // Legacy shared
	"github.com/goharbor/harbor/src/common/dao" // Data access objects
	
	configCtl "github.com/goharbor/harbor/src/controller/config"  // Controllers
	"github.com/goharbor/harbor/src/controller/health"
	"github.com/goharbor/harbor/src/controller/registry"
	
	"github.com/goharbor/harbor/src/core/api"         // Core service
	"github.com/goharbor/harbor/src/core/middlewares"
	"github.com/goharbor/harbor/src/core/service/token"
	
	"github.com/goharbor/harbor/src/lib"           // Library packages
	"github.com/goharbor/harbor/src/lib/cache"
	"github.com/goharbor/harbor/src/lib/log"
	
	// Blank imports for side effects (plugin registration)
	_ "github.com/goharbor/harbor/src/core/auth/authproxy"
	_ "github.com/goharbor/harbor/src/core/auth/db"
	_ "github.com/goharbor/harbor/src/core/auth/ldap"
	_ "github.com/goharbor/harbor/src/core/auth/oidc"
	
	_ "github.com/goharbor/harbor/src/pkg/accessory/model/base"
	_ "github.com/goharbor/harbor/src/pkg/accessory/model/cosign"
)
```

### 2. Import Redirection Patterns

#### **Aliased Imports**
```go
// Location: src/core/main.go

import (
	configCtl "github.com/goharbor/harbor/src/controller/config"
	tracelib "github.com/goharbor/harbor/src/lib/trace"
	pkguser "github.com/goharbor/harbor/src/pkg/user"
)

// Usage:
cfg := configCtl.GlobalConfig()
traced :=  tracelib.TraceWithSpan(ctx, "operation")
user, _ := pkguser.Mgr.Get(ctx, userID)
```

#### **Blank Imports (Side Effects / Plugin Registration)**
```go
// Location: src/core/main.go
// Used for initialization without directly calling

// Auth providers - all register automatically
_ "github.com/goharbor/harbor/src/core/auth/authproxy"
_ "github.com/goharbor/harbor/src/core/auth/db"
_ "github.com/goharbor/harbor/src/core/auth/ldap"
_ "github.com/goharbor/harbor/src/core/auth/oidc"
_ "github.com/goharbor/harbor/src/core/auth/uaa"

// Cache implementations
_ "github.com/goharbor/harbor/src/lib/cache/memory"
_ "github.com/goharbor/harbor/src/lib/cache/redis"

// Config stores
_ "github.com/goharbor/harbor/src/pkg/config/inmemory"

// Accessories (models)
_ "github.com/goharbor/harbor/src/pkg/accessory/model/base"
_ "github.com/goharbor/harbor/src/pkg/accessory/model/cosign"
_ "github.com/goharbor/harbor/src/pkg/accessory/model/notation"

// Audit events
_ "github.com/goharbor/harbor/src/pkg/auditext/event/config"
_ "github.com/goharbor/harbor/src/pkg/auditext/event/login"

// Scanners
_ "github.com/goharbor/harbor/src/pkg/scan/vulnerability"
```

#### **Module Factory Pattern**
```go
// Location: src/pkg/factory.go
// Central location for dependency instantiation

type Factory struct{}

func (f *Factory) InitArtifactMgr() artifact.Manager {
	// Returns registered artifact manager
}

func (f *Factory) InitProjectMgr() project.Manager {
	// Returns registered project manager
}

func (f *Factory) InitRepositoryMgr() repository.Manager {
	// Returns registered repository manager
}

// Import patterns show composition over inheritance
import (
	"github.com/goharbor/harbor/src/pkg/artifact"
	"github.com/goharbor/harbor/src/pkg/project"
	"github.com/goharbor/harbor/src/pkg/repository"
)
```

### 3. Cross-Package Integration Points

```go
// REDIRECTION FLOW: How packages reference each other

Controller Layer          Package Layer            DAO Layer
  ↓                         ↓                        ↓
src/controller/            src/pkg/                 src/pkg/
  scan/                       scan/                   scan/
    controller.go             manager.go              dao.go
    │                         │                       │
    └─ imports ────────────→  │                       │
      (pkg/scan)              └─ imports ──────────→  │
                              (pkg/scan/dao)          │
                              (lib/orm, lib/db)   ←───┘
                              (lib/log)

Data flows:
1. Controller receives request
2. Calls Manager (pkg/scan.Manager)
3. Manager calls DAO (pkg/scan.dao.DAO)
4. DAO queries Database
5. Results flow back through layers
```

---

## Core Go Methodologies Used

### 1. **Dependency Injection Pattern**

```go
// Location: src/pkg/artifact/manager.go

type Manager interface {
	Create(ctx context.Context, ...) (int64, error)
    Get(ctx context.Context, ...) (*Artifact, error)
    List(ctx context.Context, query *q.Query) ([]*Artifact, error)
}

type DefaultManager struct {
    // Dependencies injected at construction
    dao     artifact.DAO
    authMgr auth.Manager
    scanMgr scan.Manager
}

// Constructor with explicit dependencies
func NewManager(dao artifact.DAO, authMgr auth.Manager, scanMgr scan.Manager) Manager {
    return &DefaultManager{
        dao:     dao,
        authMgr: authMgr,
        scanMgr: scanMgr,
    }
}

// Usage in controller
type ArtifactController struct {
    mgr artifact.Manager
}

func NewArtifactController(mgr artifact.Manager) *ArtifactController {
    return &ArtifactController{mgr: mgr}
}

// Request handler
func (ac *ArtifactController) Get(w http.ResponseWriter, r *http.Request) {
    art, err := ac.mgr.Get(ctx, artifactID)
    // ...
}
```

### 2. **Interface-Driven Architecture**

```go
// Location: src/pkg/artifact/manager.go
// Interfaces defined to allow multiple implementations

type Manager interface {
    Create(ctx context.Context, ...) (int64, error)
    Get(ctx context.Context, ...) (*Artifact, error)
    Update(ctx context.Context, ...) error
    Delete(ctx context.Context, ...) error
    List(ctx context.Context, query *q.Query) ([]*Artifact, error)
}

type DAO interface {
    Create(ctx context.Context, ...) (int64, error)
    Get(ctx context.Context, ...) (*Artifact, error)
    Update(ctx context.Context, ...) error
    Delete(ctx context.Context, ...) error
    List(ctx context.Context, query *q.Query) ([]*Artifact, error)
}

// Multiple implementations can exist
// - DefaultManager (standard)
// - CachedManager (with caching)
// - ProxyManager (for proxy cache)

var (
    _ Manager = (*DefaultManager)(nil)
    _ Manager = (*CachedManager)(nil)
)
```

### 3. **Singleton Pattern with Sync.Once**

```go
// Location: src/lib/redis/client.go
// Ensures single instance per process

var (
    registryOnce = &sync.Once{}
    harborOnce   = &sync.Once{}
    
    registryPool redis.Pool
    harborPool   redis.Pool
)

func RegistryPool() redis.Pool {
    registryOnce.Do(func() {
        // Initialize only once
        registryPool = createRegistryPool()
    })
    return registryPool
}

func HarborPool() redis.Pool {
    harborOnce.Do(func() {
        harborPool = createHarborPool()
    })
    return harborPool
}

// Location: src/lib/encrypt/encrypt.go
var encryptOnce sync.Once

func GetEncrypter() Encrypter {
    encryptOnce.Do(func() {
        // Initialize global encrypter
    })
    return encrypter
}

// Location: src/lib/cache/cache.go
var cacheLayerOnce sync.Once

func initCacheLayer() {
    cacheLayerOnce.Do(func() {
        // Initialize cache layer
    })
}
```

### 4. **Builder/Fluent Pattern**

```go
// Location: src/lib/orm/query.go

type QueryBuilder struct {
    pageNumber int
    pageSize   int
    sorting    string
    keywords   map[string]string
}

// Fluent API for building queries
func NewQueryBuilder() *QueryBuilder {
    return &QueryBuilder{}
}

func (qb *QueryBuilder) WithPageNum(num int) *QueryBuilder {
    qb.pageNumber = num
    return qb
}

func (qb *QueryBuilder) WithPageSize(size int) *QueryBuilder {
    qb.pageSize = size
    return qb
}

func (qb *QueryBuilder) WithSorting(sort string) *QueryBuilder {
    qb.sorting = sort
    return qb
}

func (qb *QueryBuilder) Build() *q.Query {
    return &q.Query{
        PageNumber: qb.pageNumber,
        PageSize:   qb.pageSize,
        Sorting:    qb.sorting,
    }
}

// Usage
query := NewQueryBuilder().
    WithPageNum(1).
    WithPageSize(100).
    WithSorting("name asc").
    Build()
```

### 5. **Observer/Event Pattern**

```go
// Location: src/pkg/notifier/notifier.go
// Event-driven architecture

type NotificationHandler interface {
    Handle(ctx context.Context, event *Event) error
}

type NotificationWatcher struct {
    handlers map[string]HandlerIndexer
    handlerChannels map[string]*HandlerChannel
}

func (nw *NotificationWatcher) Handle(topic string, handler NotificationHandler) error {
    // Register handler for topic
}

func (nw *NotificationWatcher) Notify(notification *Notification) {
    // Trigger handlers for topic
}

// Multiple handlers can be registered per event
handlers := map[string][]NotificationHandler{
    "image.pushed": {auditHandler, scanHandler, webhookHandler},
    "scan.complete": {notificationHandler, policyEnforcer},
}
```

---

## Go Concurrency Features

### 1. **Goroutines (go keyword)**

#### Location 1: Health Check Controller
```go
// File: src/controller/health/controller.go

func (c *controller) GetHealth(_ context.Context) *OverallHealthStatus {
    var isHealthy healthy = true
    components := []*ComponentHealthStatus{}
    ch := make(chan *ComponentHealthStatus, len(registry))
    for name, checker := range registry {
        // Launch goroutine for each health check
        go check(name, checker, timeout, ch)
    }
    // Collect results
    for range len(registry) {
        componentStatus := <-ch
        if len(componentStatus.Error) != 0 {
            isHealthy = false
        }
        components = append(components, componentStatus)
    }
    return &OverallHealthStatus{
        Status:     isHealthy.String(),
        Components: components,
    }
}

// Purpose: Check multiple services concurrently
// Timeout: 60 seconds per component
// Pattern: Fan-out, Fan-in
```

#### Location 2: Scan Controller
```go
// File: src/controller/scan/base_controller.go

var wg sync.WaitGroup
for i, a := range arts {
    // Launch goroutine for each artifact scan
    go func(i int, a *ar.Artifact) {
        defer wg.Done()
        // Scan artifact
        report, err := scanner.Scan(ctx, a)
        // Store result
    }(i, a)
    wg.Add(1)
}
wg.Wait()

// Purpose: Scan multiple artifacts in parallel
// Pattern: Worker pool with WaitGroup
// Use case: Batch scanning of images
```

#### Location 3: Generic Task Pool
```go
// File: src/lib/gtask/pool.go

type Pool struct {
    stopCh chan struct{}
    wg     sync.WaitGroup
    lock   sync.Mutex
    tasks  []*task
}

func (p *Pool) Start(ctx context.Context) {
    p.lock.Lock()
    defer p.lock.Unlock()

    for _, task := range p.tasks {
        p.wg.Add(1)
        // Launch goroutine for each task
        go p.doTask(ctx, task)
    }
}

func (p *Pool) doTask(ctx context.Context, task *task) {
    defer p.wg.Done()
    for {
        select {
        case <-ctx.Done():
            return
        case <-p.stopCh:
            return
        default:
            task.fn(ctx)
            if task.interval == 0 {
                return
            }
            time.Sleep(task.interval)
        }
    }
}

// Purpose: Manage lifecycle of periodic background tasks
// Pattern: Goroutine pool with graceful shutdown
```

#### Location 4: Vulnerability Processing
```go
// File: src/pkg/scan/vulnerability/vul.go

var wg sync.WaitGroup
for ix, reportUUID := range reportUUIDs {
    // Concurrent vulnerability aggregation
    go func(ix int, reportUUID string) {
        bts, _ := fetcher(ix)
        // Process vulnerability data
    }(ix, reportUUID)
    wg.Add(1)
}
wg.Wait()

// Purpose: Fetch and aggregate vulnerability data from multiple scanners
```

#### Location 5: Project Listing
```go
// File: src/controller/project/util.go

func ListAll(ctx context.Context, chunkSize int, query *q.Query, options ...Option) <-chan Result {
    ch := make(chan Result, chunkSize)
    
    go func() {
        // Background goroutine for paginated listing
        for {
            projects, err := listProjects(ctx, query)
            for _, p := range projects {
                ch <- Result{Data: p}
            }
            if finished {
                break
            }
            query.PageNumber++
        }
        close(ch)
    }()
    
    return ch
}

// Purpose: Paginate results without blocking caller
// Pattern: Return channel from goroutine
```

### 2. **Channels (chan)**

#### Buffered Channels for Work Distribution
```go
// File: src/controller/health/controller.go

// Buffered channel for collecting health check results
ch := make(chan *ComponentHealthStatus, len(registry))

// Each worker sends result
for name, checker := range registry {
    go check(name, checker, timeout, ch)
}

// Main goroutine collects results
for range len(registry) {
    componentStatus := <-ch
}

// Advantages:
// - Prevents goroutine stalling if reader isn't ready
// - Capacity = number of concurrent senders
```

#### Unbuffered Channels for Synchronization
```go
// File: src/controller/health/controller.go

// Nested channel communication
statusChan := make(chan *ComponentHealthStatus)  // Unbuffered
go func() {
    err := checker.Check()
    statusChan <- status  // Blocks until received
}()

select {
case status := <-statusChan:
    c <- status
case <-time.After(timeout):
    // Timeout handling
}

// Purpose: Exact synchronization between goroutines
```

#### Channel for Control/Shutdown
```go
// File: src/lib/gtask/pool.go

type Pool struct {
    stopCh chan struct{}  // Signal channel
    wg     sync.WaitGroup
}

func (p *Pool) Stop() {
    close(p.stopCh)  // Signal all goroutines to stop
    p.wg.Wait()      // Wait for completion
}

func (p *Pool) doTask(ctx context.Context, task *task) {
    defer p.wg.Done()
    for {
        select {
        case <-ctx.Done():
            return
        case <-p.stopCh:  // Listen for stop signal
            return
        default:
            task.fn(ctx)
        }
    }
}

// Pattern: Signal broadcasting via closed channel
```

#### Channel for Result Streaming
```go
// File: src/controller/project/util.go

func ListAll(ctx context.Context, chunkSize int, query *q.Query) <-chan Result {
    ch := make(chan Result, chunkSize)
    
    go func() {
        for pageNumber := 1; ; pageNumber++ {
            projects, _ := list(ctx, pageNumber)
            for _, p := range projects {
                ch <- Result{Data: p}  // Stream results
            }
            if allFetched {
                break
            }
        }
        close(ch)
    }()
    
    return ch
}

// Usage
for result := range ListAll(ctx, 100, query) {
    if result.Error != nil {
        handleError(result.Error)
    } else {
        processProject(result.Data)
    }
}

// Pattern: Lazy evaluation channel
```

### 3. **WaitGroup (sync.WaitGroup)**

#### Basic Pattern
```go
// File: src/controller/scan/base_controller.go

var wg sync.WaitGroup

// Multiple artifacts to scan
for i, artifact := range artifacts {
    wg.Add(1)  // Increment waitgroup counter
    
    go func(i int, a *ar.Artifact) {
        defer wg.Done()  // Decrement when goroutine completes
        
        // Do work
        report, err := ScanArtifact(ctx, a)
        
    }(i, artifact)
}

wg.Wait()  // Block until all Done() calls

// Key points:
// - Add() called BEFORE launching goroutine
// - Done() called in defer to handle panics
// - Wait() blocks calling goroutine
```

#### Waitgroup with Error Aggregation
```go
// File: src/pkg/scan/job.go

var wg sync.WaitGroup
errors := []error{}
errorLock := sync.Mutex{}

for i, mimeType := range mimeTypes {
    wg.Add(1)
    
    go func(i int, m string) {
        defer wg.Done()
        
        report, err := fetch(i)
        if err != nil {
            errorLock.Lock()
            errors = append(errors, err)
            errorLock.Unlock()
        }
        
    }(i, mimeType)
}

wg.Wait()

// Aggregates errors from multiple goroutines
```

#### Nested Waitgroups
```go
// Similar to scan base_controller.go example

// Outer waitgroup for batch operations
var outerWg sync.WaitGroup

// Inner loops still use waitgroups
for artifact := range artifacts {
    outerWg.Add(1)
    go func(art *Artifact) {
        defer outerWg.Done()
        
        var innerWg sync.WaitGroup
        for scanner := range scanners {
            innerWg.Add(1)
            go func(s Scanner) {
                defer innerWg.Done()
                s.Scan(ctx, art)
            }(scanner)
        }
        innerWg.Wait()  // Wait for all scanners
        
    }(artifact)
}

outerWg.Wait()  // Wait for all artifacts
```

### 4. **Mutex (sync.Mutex)**

#### Protecting Shared State
```go
// File: src/controller/scan/base_controller.go

type ScanCollector struct {
    mu    sync.Mutex
    data  map[string]interface{}
}

func (sc *ScanCollector) Add(key string, value interface{}) {
    sc.mu.Lock()
    defer sc.mu.Unlock()
    
    sc.data[key] = value
}

// Purpose: Thread-safe map access
```

#### Mutex in Logger
```go
// File: src/lib/log/logger.go

type Logger struct {
    out       io.Writer
    fmtter    Formatter
    lvl       Level
    callDepth int
    fields    map[string]any
    mu        *sync.Mutex  // Shared mutex for thread-safety
    fallback  *Logger
}

func (l *Logger) Infof(format string, args ...interface{}) {
    l.mu.Lock()
    defer l.mu.Unlock()
    
    record := fmt.Sprintf(format, args...)
    // Write to output
}

// Note: Mutex stored as pointer to allow cloning functions
```

#### Mutex in Health Checker
```go
// File: src/controller/health/checker.go

type HealthChecker struct {
    sync.Mutex
    checks map[string]Status
}

func (hc *HealthChecker) CheckAll(checkers map[string]Checker) {
    for name, checker := range checkers {
        go func(n string, c Checker) {
            status := c.Check()
            
            hc.Lock()
            hc.checks[n] = status
            hc.Unlock()
            
        }(name, checker)
    }
}

// Pattern: Embedding mutex for simpler code
```

### 5. **RWMutex (sync.RWMutex)**

#### Read-Heavy Access Pattern
```go
// File: src/lib/cache/cache.go

type CacheFactory struct {
    factoriesMu sync.RWMutex
    factories   map[string]CacheFactory
}

func (cf *CacheFactory) Get(name string) CacheFactory {
    cf.factoriesMu.RLock()  // Read lock - multiple readers
    defer cf.factoriesMu.RUnlock()
    
    return cf.factories[name]
}

func (cf *CacheFactory) Register(name string, factory CacheFactory) {
    cf.factoriesMu.Lock()  // Exclusive write lock
    defer cf.factoriesMu.Unlock()
    
    cf.factories[name] = factory
}

// Advantages:
// - Multiple goroutines can read simultaneously
// - Only one goroutine can write
// - Better performance for read-heavy workloads
```

#### Configuration Manager
```go
// File: src/lib/config/config.go

type Manager struct {
    managersMU sync.RWMutex
    managers   map[string]ConfigManager
}

// Multiple readers for config retrieval
func (m *Manager) GetConfig(key string) (value interface{}, err error) {
    m.managersMU.RLock()
    defer m.managersMU.RUnlock()
    
    for _, mgr := range m.managers {
        if val, ok := mgr.Get(key); ok {
            return val, nil
        }
    }
    return nil, ErrNotFound
}

// Single writer for config updates
func (m *Manager) SetConfig(key string, value interface{}) error {
    m.managersMU.Lock()
    defer m.managersMU.Unlock()
    
    // Update all managers
    for _, mgr := range m.managers {
        mgr.Set(key, value)
    }
    return nil
}
```

#### Permission Namespace
```go
// File: src/pkg/permission/types/namespace.go

type Namespace struct {
    parsesMu sync.RWMutex
    parses   map[string]interface{}
}

// Multiple readers parse namespace
func (ns *Namespace) Parse(str string) interface{} {
    ns.parsesMu.RLock()
    if cached, ok := ns.parses[str]; ok {
        ns.parsesMu.RUnlock()
        return cached
    }
    ns.parsesMu.RUnlock()
    
    // Parse new namespace
    result := parseNamespace(str)
    
    ns.parsesMu.Lock()
    ns.parses[str] = result
    ns.parsesMu.Unlock()
    
    return result
}
```

#### OIDC Helper with RWMutex
```go
// File: src/pkg/oidc/helper.go

type OIDCHelper struct {
    sync.RWMutex
    providers map[string]Provider
}

func (h *OIDCHelper) GetProvider(name string) Provider {
    h.RLock()
    defer h.RUnlock()
    return h.providers[name]
}

func (h *OIDCHelper) UpdateProvider(name string, p Provider) {
    h.Lock()
    defer h.Unlock()
    h.providers[name] = p
}
```

### 6. **Sync.Map (Thread-Safe Map)**

#### Concurrent Cache Storage
```go
// File: src/lib/cache/memory/memory.go

type MemoryCache struct {
    storage sync.Map  // Lock-free concurrent map
}

func (mc *MemoryCache) Set(key string, value interface{}) error {
    mc.storage.Store(key, value)  // No locks needed
    return nil
}

func (mc *MemoryCache) Get(key string) (interface{}, error) {
    val, ok := mc.storage.Load(key)  // No locks needed
    if !ok {
        return nil, ErrNotFound
    }
    return val, nil
}

func (mc *MemoryCache) Delete(key string) error {
    mc.storage.Delete(key)
    return nil
}

// Advantages:
// - Lock-free for concurrent access
// - Better performance than RWMutex for high contention
// - No range iteration needed
```

#### Metadata Cache Registry
```go
// File: src/lib/orm/metadata.go

var cache = sync.Map{}

func getMetadata(t interface{}) *Metadata {
    typeName := reflect.TypeOf(t).String()
    
    // Load with minimal lock
    if meta, ok := cache.Load(typeName); ok {
        return meta.(*Metadata)
    }
    
    // Compute metadata
    meta := computeMetadata(t)
    
    // Store with minimal lock
    cache.Store(typeName, meta)
    return meta
}

// Use case: Cache reflection metadata without contention
```

#### Selector Registry
```go
// File: src/lib/selector/selectors/index/index.go

var index sync.Map

func Register(name string, selector Selector) {
    index.Store(name, selector)
}

func Get(name string) (Selector, error) {
    sel, ok := index.Load(name)
    if !ok {
        return nil, ErrNotFound
    }
    return sel.(Selector), nil
}

// Use case: Dynamic selector registration without global locks
```

#### Permission Evaluator Cache
```go
// File: src/pkg/permission/evaluator/namespace/namespace.go

type Evaluator struct {
    cache sync.Map  // Cache evaluation results
}

func (e *Evaluator) Evaluate(subject, resource, action string) bool {
    key := fmt.Sprintf("%s:%s:%s", subject, resource, action)
    
    // Load from cache
    if result, ok := e.cache.Load(key); ok {
        return result.(bool)
    }
    
    // Evaluate
    result := e.doEvaluate(subject, resource, action)
    
    // Cache result
    e.cache.Store(key, result)
    return result
}

// Use case: Cache RBAC evaluation results
```

### 7. **Sync.Once (One-Time Initialization)**

#### Encryption Initialization
```go
// File: src/lib/encrypt/encrypt.go

var encryptOnce sync.Once

func InitEncrypter() {
    encryptOnce.Do(func() {
        // This runs exactly once, even with concurrent calls
        encrypter = createEncrypter()
    })
}

// No matter how many goroutines call InitEncrypter(),
// createEncrypter() runs only once
```

#### Redis Pool Initialization
```go
// File: src/lib/redis/client.go

var (
    registryOnce = &sync.Once{}
    harborOnce   = &sync.Once{}
)

func RegistryPool() redis.Pool {
    registryOnce.Do(func() {
        // Connect to registry Redis
        registryPool = createRegistryPool()
    })
    return registryPool
}

func HarborPool() redis.Pool {
    harborOnce.Do(func() {
        // Connect to harbor Redis
        harborPool = createHarborPool()
    })
    return harborPool
}

// Handles lazy initialization safely
```

#### Config Layer Initialization
```go
// File: src/lib/cache/cache.go

var cacheLayerOnce sync.Once

func initCacheLayer() {
    cacheLayerOnce.Do(func() {
        // Initialize cache layer once
        registerDefaultCaches()
    })
}

// Ensures initialization happens exactly once
```

#### Metadata Initialization
```go
// File: src/lib/config/metadata/metadata.go

var metaDataOnce sync.Once

func GetMetaData() MetaData {
    metaDataOnce.Do(func() {
        // Initialize metadata
        metadata = loadMetadata()
    })
    return metadata
}

// Thread-safe lazy loading
```

### 8. **Worker Pool Pattern (Custom)**

#### Generic Task Worker Pool
```go
// File: src/lib/worker_pool.go

type WorkerPool interface {
    Submit(fn func() error) error
}

type workerPool struct {
    queue chan struct{}  // Semaphore pattern
}

func NewWorkerPool(size int) WorkerPool {
    return &workerPool{
        queue: make(chan struct{}, size),
    }
}

func (w *workerPool) Submit(fn func() error) error {
    w.queue <- struct{}{}  // Acquire slot
    
    go func() {
        defer func() { <-w.queue }()  // Release slot
        fn()
    }()
    
    return nil
}

// Pattern: Buffered channel as semaphore
// Limits concurrent goroutines to size
```

#### Health Check Worker Pattern
```go
// File: src/controller/health/checker.go

type HealthChecker struct {
    sync.Mutex
    checks   map[string]Status
    workers  int
}

func (hc *HealthChecker) CheckAll(checkers map[string]Checker) {
    semaphore := make(chan struct{}, hc.workers)
    
    for name, checker := range checkers {
        go func(n string, c Checker) {
            semaphore <- struct{}{}       // Acquire
            defer func() { <-semaphore }() // Release
            
            status := c.Check()
            
            hc.Lock()
            hc.checks[n] = status
            hc.Unlock()
            
        }(name, checker)
    }
}

// Pattern: Semaphore for limiting concurrency
```

### 9. **Select Pattern for Multiplexing**

#### Timeout Handling
```go
// File: src/controller/health/controller.go

func check(name string, checker health.Checker,
    timeout time.Duration, c chan *ComponentHealthStatus) {
    
    statusChan := make(chan *ComponentHealthStatus)
    go func() {
        err := checker.Check()
        statusChan <- &ComponentHealthStatus{
            Name: name,
            Status: healthy.String(),
        }
    }()

    select {
    case status := <-statusChan:
        // Got result before timeout
        c <- status
    case <-time.After(timeout):
        // Timeout occurred
        c <- &ComponentHealthStatus{
            Name: name,
            Status: unhealthy.String(),
            Error: "timeout",
        }
    }
}

// Pattern: Race between result and timeout
```

#### Multiple Channel Listening
```go
// File: src/lib/gtask/pool.go

func (p *Pool) doTask(ctx context.Context, task *task) {
    defer p.wg.Done()
    
    for {
        select {
        case <-ctx.Done():
            // Context cancelled
            return
        case <-p.stopCh:
            // Stop signal
            return
        default:
            // No signal, execute task
            task.fn(ctx)
            
            if task.interval == 0 {
                return  // One-time task
            }
            time.Sleep(task.interval)
        }
    }
}

// Pattern: Listen for cancellation/stop while working
```

#### Notifier Channel Handling
```go
// File: src/pkg/notifier/notifier.go

type HandlerChannel struct {
    boundCount uint32
    channel    chan bool  // Control concurrent execution
}

func (nw *NotificationWatcher) Notify(notification *Notification) {
    if channel := nw.handlerChannels[t]; channel != nil {
        go func(hd NotificationHandler, ch chan bool) {
            
            select {
            case ch <- true:
                // Got slot to execute
                hd.Handle(ctx, event)
                <-ch  // Release slot
            case <-ctx.Done():
                // Context cancelled
                return
            }
            
        }(handler, channel.channel)
    }
}

// Pattern: Rate limiting concurrent execution
```

### 10. **Advanced Patterns: Context Cancellation**

#### Context with Goroutines
```go
// File: src/controller/scan/base_controller.go

func TestScanImagesWithContext(ctx context.Context, images []*Image) {
    for image := range images {
        go func(img *Image) {
            // Listen for cancellation
            select {
            case <-ctx.Done():
                return  // Stop if context cancelled
            default:
                img.Scan()
            }
        }(image)
    }
}

// Parent can cancel all goroutines via context
ctx, cancel := context.WithCancel(context.Background())
defer cancel()

// On error
if err != nil {
    cancel()  // All goroutines stop
}
```

---

## Design Patterns in Harbor

### Repository Pattern

```go
// Location: src/pkg/repository/
// Interface for repository operations

type Repository interface {
    Create(ctx context.Context, repo *models.Repository) (int64, error)
    Get(ctx context.Context, projectID int64, name string) (*models.Repository, error)
    List(ctx context.Context, query *q.Query) ([]*models.Repository, error)
    Update(ctx context.Context, repo *models.Repository) error
    Delete(ctx context.Context, repositoryID int64) error
}

// Multiple implementations
// - MySQL repository
// - Mock repository for testing
```

### Strategy Pattern

```go
// Location: src/pkg/scan/vulnerability/
// Different scanning strategies

type ScannerStrategy interface {
    Scan(ctx context.Context, image *Image) (*Report, error)
}

// Implementations
// - TrivyStrategy
// - ClairStrategy
// - AqualaSecurity

// Runtime selection
func GetScanner(scannerType string) ScannerStrategy {
    switch scannerType {
    case "trivy":
        return &TrivyStrategy{}
    case "clair":
        return &ClairStrategy{}
    default:
        return &DefaultStrategy{}
    }
}
```

### Factory Pattern

```go
// Location: src/pkg/factory.go

type ManagerFactory interface {
    CreateArtifactManager() artifact.Manager
    CreateProjectManager() project.Manager
    CreateRepositoryManager() repository.Manager
}

func NewManagerFactory() ManagerFactory {
    return &defaultFactory{}
}

// Lazy initialization of managers
```

### Middleware/Decorator Pattern

```go
// Location: src/core/middlewares/

type Handler func(http.ResponseWriter, *http.Request)

func LoggingMiddleware(next Handler) Handler {
    return func(w http.ResponseWriter, r *http.Request) {
        log.Infof("Request: %s %s", r.Method, r.URL.Path)
        next(w, r)
        log.Infof("Response: %d", w.status)
    }
}

func AuthMiddleware(next Handler) Handler {
    return func(w http.ResponseWriter, r *http.Request) {
        if !isAuthenticated(r) {
            http.Error(w, "Unauthorized", 401)
            return
        }
        next(w, r)
    }
}

// Chain middleware
handler := LoggingMiddleware(AuthMiddleware(CoreHandler))
```

---

## Error Handling Patterns

### Wrapped Errors

```go
// Location: src/pkg/scan/job.go

import "github.com/pkg/errors"

// Add context to errors
if err != nil {
    return errors.Wrap(err, "scan job: get client")
}

// Unwrap errors
cause := errors.Cause(err)
```

### Custom Error Types

```go
// Location: src/lib/errors/

type Error interface {
    Code() int
    Error() string
}

type ErrorImpl struct {
    code    int
    message string
}

func (e *ErrorImpl) Code() int {
    return e.code
}

func (e *ErrorImpl) Error() string {
    return e.message
}
```

### Error Aggregation

```go
// Location: src/pkg/scan/job.go

var errs []error
errlLock := sync.Mutex{}

for range scanners {
    go func() {
        report, err := scan()
        if err != nil {
            errLock.Lock()
            errs = append(errs, err)
            errLock.Unlock()
        }
    }()
}

// Later: handle collected errors
if len(errs) > 0 {
    return fmt.Errorf("multiple errors: %v", errs)
}
```

---

## Context Usage Patterns

### Context as Function Parameter

```go
// Located throughout codebase
// Every I/O operation takes context

func (m *Manager) Get(ctx context.Context, id int64) (*Model, error) {
    // Use context for database query timeout
    result, err := m.dao.Get(ctx, id)
    
    return result, err
}

// Context propagation
func (c *Controller) Get(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()  // Get from request
    
    // Pass to business logic
    model, err := c.mgr.Get(ctx, id)
}
```

### Context with Values

```go
// Location: src/lib/log/

type contextKey struct {
    name string
}

var userKey = &contextKey{"user"}

func NewContextWithUser(ctx context.Context, user *User) context.Context {
    return context.WithValue(ctx, userKey, user)
}

func UserFromContext(ctx context.Context) (*User, bool) {
    user, ok := ctx.Value(userKey).(*User)
    return user, ok
}

// Usage
ctx = NewContextWithUser(ctx, currentUser)
user, _ := UserFromContext(ctx)
```

### Context Cancellation

```go
// Location: src/controller/health/

ctx, cancel := context.WithCancel(context.Background())
defer cancel()

// Propagate to goroutines
go func() {
    select {
    case <-ctx.Done():
        // Cancelled
        return
    default:
        // Continue work
    }
}()

// Cancel all
cancel()
```

### Context with Timeout

```go
// Common pattern for API operations

ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

result, err := someOperation(ctx)
// If operation takes > 5s, context cancels automatically
```

---

## Interface-Based Design

### Core Interfaces

```go
// Location: src/pkg/

// Artifact operations
type ArtifactManager interface {
    Create(ctx context.Context, ...) (int64, error)
    Get(ctx context.Context, ...) (*Artifact, error)
    Update(ctx context.Context, ...) error
    Delete(ctx context.Context, ...) error
    List(ctx context.Context, query *q.Query) ([]*Artifact, error)
}

// Project operations
type ProjectManager interface {
    Create(ctx context.Context, ...) (int64, error)
    Get(ctx context.Context, ...) (*Project, error)
    Update(ctx context.Context, ...) error
    Delete(ctx context.Context, ...) error
    List(ctx context.Context, query *q.Query) ([]*Project, error)
}

// Repository operations  
type RepositoryManager interface {
    Create(ctx context.Context, ...) (int64, error)
    Get(ctx context.Context, ...) (*Repository, error)
    List(ctx context.Context, query *q.Query) ([]*Repository, error)
}

// Scanner operations
type ScannerManager interface {
    ListRegistrations(ctx context.Context) ([]*scanner.Registration, error)
    GetRegistration(ctx context.Context, registrationUUID string) (*scanner.Registration, error)
}

// All follow pattern: (ctx context.Context, ...) (T, error)
```

### Assertion Pattern

```go
// Verify interface implementation at compile time

var (
    _ ArtifactManager = (*DefaultArtifactManager)(nil)
    _ ArtifactManager = (*CachedArtifactManager)(nil)
    _ ProjectManager  = (*DefaultProjectManager)(nil)
)

// If implementation changes and doesn't match interface,
// compilation fails immediately
```

---

## Dependency Injection Patterns

### Constructor Injection

```go
// Location: src/controller/scan/

type BaseController struct {
    mgr          ArtifactManager
    scanMgr      ScanManager
    registryMgr  RegistryManager
    taskMgr      TaskManager
}

// Constructor with explicit dependencies
func NewBaseController(
    mgr ArtifactManager,
    scanMgr ScanManager,
    registryMgr RegistryManager,
    taskMgr TaskManager,
) *BaseController {
    return &BaseController{
        mgr:         mgr,
        scanMgr:     scanMgr,
        registryMgr: registryMgr,
        taskMgr:     taskMgr,
    }
}

// Usage
controller := NewBaseController(
    artifact.Mgr,
    scan.Mgr,
    registry.Mgr,
    task.Mgr,
)
```

### Service Locator Pattern (Limited Use)

```go
// Location: src/pkg/
// Used for global managers accessible across codebase

var (
    // Global singletons
    Mgr = NewManager()
)

// Access from anywhere
func SomeFunction() {
    artifact, _ := artifact.Mgr.Get(ctx, id)
}

// Disadvantages:
// - Hidden dependencies
// - Hard to test
// - Not recommended, used sparingly in Harbor
```

---

## Summary of Go Patterns in Harbor

### Concurrency Patterns Used

| Pattern | Location | Purpose | 
|---------|----------|---------|
| **Goroutines** | `controller/health`, `controller/scan`, `lib/gtask` | Fan-out heavy workloads |
| **Channels** | `controller/health`, `controller/project` | Inter-goroutine communication |
| **WaitGroup** | `controller/scan`, `pkg/scan/vulnerability` | Synchronize goroutine completion |
| **Mutex** | `controller/scan`, `lib/log`, `controller/health` | Protect shared state |
| **RWMutex** | `lib/cache`, `lib/config`, `pkg/permission` | Read-heavy concurrent access |
| **Sync.Map** | `lib/cache/memory`, `lib/orm`, `lib/selector` | Lock-free concurrent storage |
| **Sync.Once** | `lib/encrypt`, `lib/redis`, `lib/config` | One-time initialization |
| **Select** | `controller/health`, `lib/gtask`, `pkg/notifier` | Multiplexing channels |
| **Context** | All I/O operations | Cancellation and timeouts |
| **Worker Pool** | `lib/worker_pool`, `controller/health` | Limit concurrent work |

### General Design Patterns

| Pattern | Usage |
|---------|-------|
| **Dependency Injection** | Controllers, Managers, DAOs |
| **Interface-Driven Design** | All managers and DAOs |
| **Singleton + Sync.Once** | Global instances (Redis pool, Encrypter) |
| **Repository Pattern** | Data access layer |
| **Factory Pattern** | Manager instantiation |
| **Strategy Pattern** | Scanner selection, Auth providers |
| **Observer/Event** | Notification system |
| **Middleware** | HTTP request pipeline |
| **Builder Pattern** | Query construction (fluent API) |

### Best Practices Followed

1. **Always pass context.Context** as first parameter
2. **Use interfaces** for all services
3. **Constructor injection** for dependencies
4. **Defer for cleanup** (especially locks)
5. **Goroutines launched with explicit data** (closure parameters)
6. **WaitGroup.Add() before goroutine** launch
7. **Select for multiplexing** channels
8. **Sync.Once for initialization** safety
9. **Error wrapping** for context
10. **Concurrent map access** via Sync.Map or RWMutex

This comprehensive understanding of Harbor's Go patterns enables you to navigate, modify, and extend the codebase effectively!
