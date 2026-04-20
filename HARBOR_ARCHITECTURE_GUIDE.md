# Harbor - Complete End-to-End Architecture Guide

## Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture Diagram](#architecture-diagram)
3. [Core Components](#core-components)
4. [Folder Structure Breakdown](#folder-structure-breakdown)
5. [Technology Stack](#technology-stack)
6. [Data Flow & Communication Patterns](#data-flow--communication-patterns)
7. [Key Services Explained](#key-services-explained)
8. [Development Workflow](#development-workflow)
9. [Deployment Architecture](#deployment-architecture)

---

## Project Overview

**Harbor** is a Cloud Native Computing Foundation (CNCF) open-source trusted cloud-native registry project. It extends Docker Distribution with enterprise features for container image and Helm chart management.

### Key Capabilities:
- **Registry Management**: Stores and manages container images and Helm charts
- **Security**: Vulnerability scanning, content signing, access control
- **Replication**: Multi-registry synchronization with policies
- **RBAC**: Role-based access control with project-based permissions
- **Auditing**: Complete activity logging and tracking
- **Authentication**: Support for LDAP/AD, OIDC, and local databases
- **UI Portal**: Web-based management interface
- **RESTful API**: Programmatic access with Swagger documentation

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                         HARBOR SYSTEM                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │   Browser   │  │   Docker CLI │  │  REST API    │              │
│  │   Portal    │  │   (push/pull)│  │  Clients     │              │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘              │
│         │                  │                 │                     │
│         └──────────────────┼─────────────────┘                     │
│                            │                                       │
│              ┌─────────────▼──────────────┐                       │
│              │     NGINX (Reverse Proxy)  │                       │
│              │     (Port mapping, TLS)    │                       │
│              └─────────────┬──────────────┘                       │
│                            │                                       │
│       ┌────────────────────┼────────────────────┐                │
│       │                    │                    │                │
│  ┌────▼─────────┐  ┌──────▼─────────┐  ┌──────▼──────────┐     │
│  │  CORE API    │  │   REGISTRY     │  │  REGISTRY CTRL  │     │
│  │  Service     │  │   (Docker      │  │  (Docker        │     │
│  │              │  │   Distribution)│  │   Storage)      │     │
│  │ • Projects   │  │                │  │                 │     │
│  │ • Users      │  │ • Image Push   │  │ • Garbage Col   │     │
│  │ • Replication│  │ • Image Pull   │  │ • Blob Server   │     │
│  │ • Scanning   │  │ • Manifests    │  │ • Media type    │     │
│  │ • Policies   │  │                │  │   handlers      │     │
│  └──────┬───────┘  └────────────────┘  └─────────────────┘     │
│         │                                                         │
│         │         ┌──────────────────────────────┐               │
│         └────────►│    DATABASE (PostgreSQL)     │               │
│                   │  (Metadata & Configuration)  │               │
│                   └──────────────────────────────┘               │
│                                                                  │
│  ┌────────────────────────────────────────────────┐             │
│  │           JOB SERVICE (Background Tasks)       │             │
│  │  • Replication jobs                            │             │
│  │  • Scanning jobs                               │             │
│  │  • Garbage collection                          │             │
│  │  • Retention jobs                              │             │
│  │  • Webhooks notification                       │             │
│  │  • P2P preheat                                 │             │
│  │  (Uses Redis for job queue)                    │             │
│  └────────────────────────────────────────────────┘             │
│                                                                  │
│  ┌────────────────────────────────────────────────┐             │
│  │           EXTERNAL SERVICES                    │             │
│  │  • Trivy Scanner (vulnerability scanning)      │             │
│  │  • LDAP/AD/OIDC (authentication)               │             │
│  │  • Redis (caching & job queue)                 │             │
│  │  • Remote Registries (replication)             │             │
│  │  • Notary (content trust & signing)            │             │
│  │  • Webhook endpoints (notifications)           │             │
│  └────────────────────────────────────────────────┘             │
│                                                                  │
│  ┌────────────────────────────────────────────────┐             │
│  │           OBJECT STORAGE (Images/Blobs)        │             │
│  │  • Filesystem, S3, Azure, GCS, etc.            │             │
│  │  (Configured via harbor.yml)                   │             │
│  └────────────────────────────────────────────────┘             │
│                                                                  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Core Components

### 1. **Core Service** (Harbor API Backend)
- **Purpose**: Main API server managing projects, users, policies, and orchestration
- **Languages**: Go (Beego framework)
- **Key Responsibilities**:
  - RESTful API endpoints (v2.0 Swagger)
  - User & project management
  - RBAC policies
  - Replication scheduling
  - Scanning policies
  - Configuration management
- **Entry Point**: `src/core/main.go`
- **API Routes**: `src/core/api/`

### 2. **Registry Service** (Docker Distribution)
- **Purpose**: Compatible OCI-compliant container image registry
- **Languages**: Go (Docker Distribution compatible)
- **Key Responsibilities**:
  - Image push/pull operations
  - Manifest & blob management
  - OCI compliance
  - Image indexing
- **Code Location**: `src/controller/registry/`

### 3. **Registry Controller** (Registry CTL)
- **Purpose**: Registry control operations (garbage collection, maintenance)
- **Languages**: Go
- **Key Responsibilities**:
  - Garbage collection of dangling images
  - Blob cleanup
  - Repository deletion
- **Code Location**: `src/registryctl/`

### 4. **Job Service** (Background Task Processor)
- **Purpose**: Asynchronous job queue and execution engine
- **Languages**: Go (Based on gocraft/work)
- **Key Responsibilities**:
  - Image replication
  - Vulnerability scanning
  - Retention cleanup
  - P2P preheat
  - Webhook notifications
  - Image scanning on push
- **Code Location**: `src/jobservice/`
- **Queue Backend**: Redis

### 5. **Portal** (Web UI)
- **Purpose**: User-friendly web interface
- **Languages**: TypeScript/Angular
- **Key Responsibilities**:
  - Project management UI
  - Image browsing
  - User management
  - Scanning results visualization
  - Configuration management
- **Code Location**: `src/portal/`

### 6. **NGINX** (Reverse Proxy)
- **Purpose**: Entry point, SSL termination, routing
- **Languages**: Nginx config
- **Key Responsibilities**:
  - HTTP/HTTPS routing
  - TLS termination
  - Port mapping
  - Load balancing
- **Config Location**: `make/photon/nginx/`

---

## Folder Structure Breakdown

### Root Level (`/`)
```
harbor/
├── api/                    # API specifications (Swagger/OpenAPI)
│   └── v2.0/              # Harbor v2.0 REST API definitions
│       └── swagger.yaml    # Complete OpenAPI spec
│
├── contrib/               # Community contributions
│   ├── backup-restore/    # Backup/restore scripts
│   ├── deploying_using_docker_machine.md
│   └── grafana-dashboard/ # Monitoring dashboards
│
├── docs/                  # Documentation
│   └── signature-verification.md
│
├── make/                  # Build & deployment resources
│   ├── checkenv.sh        # Environment validation
│   ├── common.sh          # Common build functions
│   ├── harbor.yml.tmpl    # Configuration template
│   ├── install.sh         # Installation script
│   ├── prepare            # Preparation script
│   ├── pushimage.sh       # Image push script
│   └── photon/            # Docker image definitions for Harbor
│       ├── Makefile
│       ├── core/          # Harbor Core Dockerfile
│       ├── db/            # PostgreSQL Dockerfile
│       ├── nginx/         # Nginx config
│       ├── portal/        # Portal Dockerfile
│       ├── registry/      # Registry Dockerfile
│       ├── jobservice/    # Job Service Dockerfile
│       ├── redis/         # Redis Dockerfile
│       ├── trivy-adapter/ # Trivy scanner adapter
│       ├── registryctl/   # Registry controller Dockerfile
│       ├── exporter/      # Metrics exporter
│       ├── log/           # Log configuration
│       └── prepare/       # Image preparation scripts
│
├── src/                   # Main source code
│   ├── cmd/               # Command-line tools & migration scripts
│   ├── common/            # Shared utilities & DAOs
│   ├── controller/        # Business logic controllers
│   ├── core/              # Core API service
│   ├── jobservice/        # Background job processor
│   ├── lib/               # Library utilities
│   ├── migration/         # Database migrations
│   ├── pkg/               # Reusable packages
│   ├── portal/            # Web UI (Angular)
│   ├── registryctl/       # Registry control service
│   └── go.mod             # Go module definition
│
├── tests/                 # Test suite
│   ├── apitests/          # API integration tests
│   ├── e2e_setup/         # End-to-end test setup
│   ├── robot-cases/       # Robot Framework tests
│   ├── testcases/         # Test cases
│   ├── ci/                # CI/CD configurations
│   └── resources/         # Test resources
│
├── tools/                 # Development & utility tools
│   ├── copyright/         # Copyright header checker
│   ├── migrate_chart/     # Chart migration tools
│   ├── mockery/           # Mock generation
│   ├── release/           # Release automation
│   ├── spectral/          # Swagger linting
│   └── swagger/           # Swagger codegen
│
├── Makefile               # Main build file
├── README.md              # Project documentation
├── VERSION                # Current version
├── SECURITY.md            # Security policy
├── LICENSE                # Apache 2.0 License
└── go.mod, go.sum        # Go module files (legacy, actual at src/)
```

### Source Code Structure (`src/`)

#### **cmd/** - Command-line Tools
```
cmd/
├── exporter/              # Metrics exporter tool
├── standalone-db-migrator/ # Standalone database migration tool
└── swagger/               # Swagger code generation
```
Used for: Database migrations, metrics collection, API code generation

#### **common/** - Shared Utilities
```
common/
├── api/                   # API base structures
├── config/                # Configuration management
├── dao/                   # Database access objects (legacy)
├── http/                  # HTTP utilities
├── job/                   # Job queue interfaces
├── models/                # Data models
├── rbac/                  # Role-based access control
├── registryctl/           # Registry control utilities
├── secret/                # Secret management
├── security/              # Security utilities
└── utils/                 # General utilities
```
Purpose: Shared code used across services

#### **controller/** - Business Logic Layer (34 sub-packages)
```
controller/
├── artifact/              # Container image & artifact management
├── blob/                  # Blob storage management
├── config/                # System configuration
├── event/                 # Event handling & webhooks
├── gc/                    # Garbage collection controller
├── health/                # Health check endpoints
├── icon/                  # Icon/logo management
├── immutable/             # Immutable tag rules
├── jobmonitor/            # Job monitoring
├── jobservice/            # Job service integration
├── ldap/                  # LDAP integration
├── member/                # Project member management
├── p2p/                   # P2P preheat distribution
├── project/               # Project management
├── proxy/                 # Proxy cache controller
├── purge/                 # Purge audit logs
├── quota/                 # Storage quota management
├── registry/              # Registry service control
├── replication/           # Image replication
├── repository/            # Repository operations
├── retention/             # Image retention policies
├── robot/                 # Robot account management
├── scan/                  # Vulnerability scanning
├── scandataexport/        # Scan result export
├── scanner/               # Scanner adapter management
├── securityhub/           # Security hub aggregation
├── systemartifact/        # System-generated artifacts
├── systeminfo/            # System information
├── tag/                   # Tag management
├── task/                  # Task management
├── user/                  # User management
├── usergroup/             # User group management
└── webhook/               # Webhook management
```
Purpose: Core business logic organized by domain

#### **core/** - API Service (Main Server)
```
core/
├── main.go                # Application entry point
├── api/                   # API route handlers (v2 endpoints)
├── auth/                  # Authentication plugins
│   ├── authproxy/
│   ├── db/                # Database auth
│   ├── ldap/              # LDAP auth
│   ├── oidc/              # OpenID Connect
│   └── uaa/               # UAA authentication
├── controllers/           # Request handlers (legacy)
├── middlewares/           # HTTP middlewares
├── service/               # Business services
├── session/               # Session management
├── utils/                 # Core utilities
└── views/                 # API response templates
```
Purpose: REST API implementation and request handling

#### **jobservice/** - Background Job Processing
```
jobservice/
├── main.go                # Job service entry point
├── api/                   # Job REST API
├── core/                  # Core job logic
├── job/                   # Job type definitions
├── worker/                # Worker pool management
└── config/                # Job service configuration
```
Purpose: Asynchronous job execution (replication, scanning, etc.)

#### **lib/** - Library Utilities (48 modules)
```
lib/
├── cache/                 # Caching utilities
├── config/                # Configuration management
├── encode/                # Encoding utilities
├── encrypt/               # Encryption utilities
├── errors/                # Error handling
├── gtask/                 # Generic task utilities
├── http/                  # HTTP utilities
├── icon/                  # Icon utilities
├── log/                   # Logging framework
├── metric/                # Metrics collection
├── orm/                   # ORM utilities
├── redis/                 # Redis client wrappers
├── retry/                 # Retry logic
├── selector/              # Selection algorithms
├── trace/                 # Distributed tracing
└── ...                    # Many utility modules
```
Purpose: Reusable library code (copied from common/)

#### **pkg/** - Reusable Packages (38 sub-packages)
```
pkg/
├── accessory/             # Artifact accessories (SBOM, signatures)
├── allowlist/             # CVE allowlist management
├── artifact/              # Artifact manipulation
├── audit/                 # Audit log management
├── authproxy/             # Auth proxy integration
├── blob/                  # Blob operations
├── chart/                 # Helm chart handling
├── clients/               # External service clients
├── config/                # Configuration
├── distribution/          # Docker Distribution compatibility
├── exporter/              # Metrics exporting
├── immutable/             # Immutable rules
├── joblog/                # Job logging
├── ldap/                  # LDAP operations
├── label/                 # Label management
├── member/                # Project membership
├── notification/          # Event notifications
├── oidc/                  # OIDC operations
├── p2p/                   # P2P distribution
├── permission/            # Permission checking
├── project/               # Project operations
├── proxy/                 # Proxy cache
├── quota/                 # Quota management
├── rbac/                  # RBAC models
├── reg/                   # Registry operations
├── replication/           # Replication logic
├── repository/            # Repository operations
├── retention/             # Retention policies
├── robot/                 # Robot account operations
├── scan/                  # Scanning integration
├── scheduler/             # Job scheduling
├── securityhub/           # Security hub
├── systemartifact/        # System artifacts
├── systeminfo/            # System info
├── tag/                   # Tag operations
├── task/                  # Task handling
├── token/                 # Token generation
├── user/                  # User operations
├── usergroup/             # User group operations
└── version/               # Version management
```
Purpose: Core domain logic packages used by controllers

#### **portal/** - Web UI
```
portal/
├── src/
│   ├── app/               # Angular application
│   │   ├── base/          # Base components
│   │   │   ├── left-side-nav/
│   │   │   ├── project/
│   │   │   ├── repository/
│   │   │   ├── users/
│   │   │   └── ...
│   │   ├── shared/        # Shared modules
│   │   │   ├── components/
│   │   │   ├── directives/
│   │   │   ├── pipes/
│   │   │   ├── services/
│   │   │   └── units/
│   │   └── app.module.ts
│   ├── assets/            # Static assets
│   └── main.ts            # Entry point
├── angular.json           # Angular config
├── tsconfig.json          # TypeScript config
└── package.json           # Dependencies
```
Purpose: Web UI implementation

#### **registryctl/** - Registry Control Service
```
registryctl/
├── main.go                # Registry controller entry
├── config/                # Configuration
├── handler/               # HTTP handlers
└── ...
```
Purpose: Registry maintenance operations

#### **migration/** - Database Migrations
```
migration/
├── migrator/              # Core migration logic
└── versions/              # Migration versioned files
```
Purpose: Database schema upgrades

---

## Technology Stack

### **Backend**
- **Language**: Go 1.25.7
- **Frameworks**:
  - Beego v2 (Web framework for Core API)
  - gorilla/mux (HTTP routing)
  - Swagger/OpenAPI for API specs
- **Databases**:
  - PostgreSQL (Primary metadata)
  - Redis (Job queue, caching)
- **Key Libraries**:
  - Docker Distribution (Registry compatibility)
  - go-ldap (LDAP integration)
  - coreos/go-oidc (OIDC support)
  - casbin (RBAC enforcement)
  - google-go-containerregistry (Image handling)
  - golang-migrate (Database migrations)

### **Frontend**
- **Language**: TypeScript
- **Framework**: Angular (latest versions)
- **UI Library**: Clarity Design System (@clr/angular)
- **Build Tool**: Angular CLI
- **Dependencies**: RxJS, ng-translate, ngx-clipboard, etc.

### **Deployment**
- **Containerization**: Docker
- **Orchestration**: Docker Compose (single-node), Kubernetes (Helm charts)
- **Base Images**: Photon Linux (Harbor's minimal Linux distribution)

### **Monitoring & Security**
- **Scanning**: Trivy (vulnerability scanner)
- **Signing**: Notary/Docker Content Trust
- **Auditing**: PostgreSQL audit logs
- **Metrics**: Prometheus-compatible exporter

---

## Data Flow & Communication Patterns

### **1. Image Push Flow**
```
Docker Client → NGINX (port 443)
            ↓
    Registry Service (OCI compatibility)
            ↓
    Blob Storage (S3/filesystem/etc.)
    Registry DB (metadata)
            ↓
    Job Service (trigger scanning if enabled)
            ↓
    Trivy Scanner (vulnerability scan)
            ↓
    Core Service (update scan results in DB)
```

### **2. Replication Flow**
```
Replication Policy Trigger
            ↓
    Core API schedules replication job
            ↓
    Job Service picks up job
            ↓
    Replication Handler (in Job Service)
            ↓
    Connects to remote registry
            ↓
    Pulls image from source
            ↓
    Pushes to target registry
            ↓
    Updates replication status in DB
```

### **3. User Authentication Flow**
```
Portal/API Request (username + password)
            ↓
    Core API Auth Middleware
            ↓
    Auth Provider Selection (DB/LDAP/OIDC/AuthProxy)
            ↓
    External Auth Service or Local DB verification
            ↓
    Session Created / JWT Token Generated
            ↓
    Request proceeds with authorization checks
```

### **4. Configuration Management Flow**
```
harbor.yml (system configuration)
            ↓
    prepare script (config preprocessing)
            ↓
    Core Service (reads via config controller)
            ↓
    Database (stores dynamic config changes)
            ↓
    All services (fetch config on startup/via API)
```

---

## Key Services Explained

### **Core Service** (`:8080` internally, `:443` externally via NGINX)
- **Responsibility**: Main API backend
- **What it does**:
  - Handles all RESTful API requests
  - Manages projects, users, RBAC
  - Orchestrates replication, scanning, retention
  - Manages webhooks and notifications
  - Provides authentication/authorization
- **Key Endpoints**:
  - `/api/v2/projects/*` - Project management
  - `/api/v2/users/*` - User operations
  - `/api/v2/repositories/*` - Repository management
  - `/api/v2/scan/*` - Scanning operations
  - `/api/v2/replication/*` - Replication policies
  - `/api/v2/configurations/*` - System configuration

### **Registry Service** (`:5000` internally)
- **Responsibility**: OCI-compliant image registry
- **What it does**:
  - Handles image push/pull
  - Manages manifests and blobs
  - Compatible with Docker, Podman, Kubernetes
  - Stores layers in blob storage backend
- **Key Operations**:
  - `GET /v2/` - Root check
  - `POST /v2/{name}/blobs/uploads/` - Blob upload
  - `GET /v2/{name}/manifests/{ref}` - Manifest retrieval
  - `PUT /v2/{name}/manifests/{ref}` - Manifest upload

### **Job Service** (`:8888` internally)
- **Responsibility**: Asynchronous job processing
- **What it does**:
  - Executes replication jobs
  - Runs vulnerability scans
  - Performs garbage collection
  - Handles retention policies
  - Sends webhook notifications
  - Executes P2P preheat
- **Job Queue**: Redis-backed persistent queue
- **Worker Pool**: Configurable number of workers

### **Registry Controller** (`:8080` with special routes)
- **Responsibility**: Registry maintenance
- **What it does**:
  - Garbage collection of untouched blobs
  - Blob cleanup after image deletion
  - Registry database operations
  - Blob purging

### **NGINX** (`:80`, `:443`)
- **Responsibility**: Entry point and reverse proxy
- **What it does**:
  - TLS termination
  - Routes requests to Core or Registry
  - Handles compression
  - Manages SSL certificates
  - Acts as load balancer

---

## Development Workflow

### **Building the Project**

```bash
# Navigate to Harbor directory
cd harbor

# Full build (compile, build images, install)
make install

# Compile only
make compile

# Build Docker images only
make build

# Clean up
make clean
```

### **File Organization for Development**

**If you want to modify...**

1. **API Endpoints** → Edit `src/controller/<domain>/` and `src/core/api/`
2. **Business Logic** → Edit `src/pkg/<domain>/` packages
3. **Database Model** → Edit `src/pkg/` DAO layer, then create migration in `src/migration/`
4. **UI Features** → Edit `src/portal/src/app/`
5. **Job Types** → Edit `src/jobservice/job/` to define new job types
6. **Authentication** → Edit `src/core/auth/` to add new auth methods
7. **Configuration** → Edit `src/common/config/` and `make/harbor.yml.tmpl`

### **Entry Points**

- **Core Service**: `src/core/main.go` → Starts API server
- **Job Service**: `src/jobservice/main.go` → Starts job processor
- **Registry**: Embedded in Docker Distribution (handled by Core)
- **Portal**: `src/portal/src/main.ts` → Angular bootstrap

### **Testing**

```bash
# API tests
cd tests/apitests
python3 -m pytest

# E2E tests
cd tests/
bash integration.sh

# Unit tests
go test ./...
```

---

## Deployment Architecture

### **Single-Node Deployment** (Docker Compose)
```
┌─────────────────────────────────┐
│   Docker Compose (docker-compose.yml)  │
├─────────────────────────────────┤
│  ├─ nginx          (reverse proxy)     │
│  ├─ core           (main API)          │
│  ├─ registry       (image store)       │
│  ├─ registryctl    (registry control)  │
│  ├─ jobservice     (background jobs)   │
│  ├─ postgresql     (metadata DB)       │
│  ├─ redis          (cache & queue)     │
│  ├─ trivy-adapter  (scanning)          │
│  └─ log            (logging)           │
└─────────────────────────────────┘
```

### **Kubernetes Deployment** (Helm Chart)
- Uses `harbor-helm` repository
- Separates each service into pods
- StatefulSet for PostgreSQL and Redis
- Ingress for external access
- PersistentVolumes for data storage

### **Configuration** (`harbor.yml`)
**Key sections:**
- `hostname`: External access URL
- `https`: SSL/TLS settings
- `external_redis`: Redis connection
- `external_database`: PostgreSQL connection (if external)
- `storage`: Blob storage backend (filesystem, S3, Azure, GCS)
- `auth_mode`: Authentication method (db, ldap, oidc, uaa)
- `project_creation_restriction`: Who can create projects
- `proxy_cache`: Proxy cache settings
- `scan_all_on_push`: Auto-scan configuration

---

## Quick Navigation Guide

| What You Need | Location |
|---|---|
| API Specification | `api/v2.0/swagger.yaml` |
| Installation guide | `make/install.sh` + `docs/` |
| System configuration template | `make/harbor.yml.tmpl` |
| Docker image definitions | `make/photon/` |
| Core API implementation | `src/core/` |
| Business logic | `src/pkg/` |
| Database models | `src/common/dao/` + `src/pkg/` |
| Web UI | `src/portal/src/app/` |
| Background jobs | `src/jobservice/` |
| Database migrations | `src/migration/versions/` |
| Integration tests | `tests/apitests/` |
| End-to-end tests | `tests/robot-cases/` |

---

## Summary

Harbor is a sophisticated microservices-based container registry with:

1. **Multiple independent services** communicating via APIs and message queues
2. **Layered architecture**: Controllers → Services (pkg) → Database
3. **Plugin-based design**: Auth methods, scanners, storage backends
4. **Enterprise features**: RBAC, audit logs, replication, scanning
5. **Cloud-native deployment**: Docker Compose and Kubernetes ready

Understanding Harbor requires knowing:
- How the **Core API** orchestrates operations
- How the **Job Service** executes async tasks
- How the **Registry** stores and serves images
- How **authentication** is plugged in
- How **policies** drive automated workflows

The codebase is well-organized by domain (`controller/` → `pkg/`), making it easy to trace features end-to-end.
