# n8n Architecture Documentation

Dokumentasi arsitektur lengkap untuk setup n8n local development dengan PostgreSQL dan Redis.

## Table of Contents

- [System Architecture](#system-architecture)
- [Component Details](#component-details)
- [Data Flow](#data-flow)
- [Resource Management](#resource-management)
- [Network Architecture](#network-architecture)
- [Deployment Architecture](#deployment-architecture)
- [Data Persistence](#data-persistence)

---

## System Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Docker Network"
        subgraph "n8n Container"
            N8N[n8n Application<br/>Port: 5678<br/>Mode: Development]
            N8N_FEATURES["• Debug Logging<br/>• Extended Timeouts<br/>• Full Function Access<br/>• Diagnostics Enabled"]
        end
        
        subgraph "PostgreSQL Container"
            PG[(PostgreSQL Database<br/>Port: 5432 exposed)]
            PG_DATA[("./data/postgres")]
        end
        
        subgraph "Redis Container"
            REDIS[(Redis Cache/Queue<br/>Port: 6379 exposed)]
            REDIS_DATA[("./data/redis")]
        end
    end
    
    subgraph "Host Machine"
        USER[👤 Developer<br/>Browser]
        TOOLS["🔧 Dev Tools<br/>• pgAdmin/DBeaver<br/>• RedisInsight"]
        DATA_DIR["📁 ./data/<br/>• n8n/<br/>• files/"]
    end
    
    USER -->|http://localhost:5678| N8N
    TOOLS -->|Port 5432| PG
    TOOLS -->|Port 6379| REDIS
    
    N8N -->|Database Queries| PG
    N8N -->|Queue/Cache| REDIS
    N8N -.->|Workflows & Config| DATA_DIR
    
    PG -.->|Persistent Data| PG_DATA
    REDIS -.->|Persistent Data| REDIS_DATA
    
    style N8N fill:#1e88e5,stroke:#0d47a1,color:#fff
    style N8N_FEATURES fill:#42a5f5,stroke:#1976d2,color:#fff
    style PG fill:#336791,stroke:#1a3a52,color:#fff
    style REDIS fill:#dc382d,stroke:#a41e11,color:#fff
    style USER fill:#4caf50,stroke:#2e7d32,color:#fff
    style TOOLS fill:#ff9800,stroke:#e65100,color:#fff
```

---

## Component Details

### Service Overview

```mermaid
graph LR
    subgraph "Services"
        A[n8n<br/>Workflow Engine]
        B[(PostgreSQL<br/>Database)]
        C[(Redis<br/>Cache/Queue)]
    end
    
    subgraph "Features"
        D[Debug Mode]
        E[Extended Timeouts]
        F[Function Nodes]
        G[Diagnostics]
    end
    
    subgraph "Data Storage"
        H[Workflows]
        I[Credentials]
        J[Executions]
        K[Settings]
    end
    
    A --> D
    A --> E
    A --> F
    A --> G
    
    A --> B
    B --> H
    B --> I
    B --> J
    B --> K
    
    A --> C
    
    style A fill:#1e88e5,color:#fff
    style B fill:#336791,color:#fff
    style C fill:#dc382d,color:#fff
```

### Component Specifications

| Component | Image | Version | CPU Limit | Memory Limit | Port | Exposed |
|-----------|-------|---------|-----------|--------------|------|---------|
| **n8n** | `n8nio/n8n` | stable | 4 cores | 4GB | 5678 | ✅ |
| **PostgreSQL** | `postgres` | latest | - | - | 5432 | ✅ |
| **Redis** | `redis` | latest | - | - | 6379 | ✅ |

---

## Data Flow

### Workflow Execution Flow

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant Browser as Browser
    participant N8N as n8n
    participant PG as PostgreSQL
    participant Redis as Redis
    participant FS as File System
    
    Dev->>Browser: Open n8n UI
    Browser->>N8N: GET /
    N8N-->>Browser: Return UI
    
    Dev->>Browser: Create Workflow
    Browser->>N8N: POST /workflow
    N8N->>PG: INSERT workflow
    PG-->>N8N: Workflow ID
    N8N-->>Browser: Workflow Created
    
    Dev->>Browser: Execute Workflow
    Browser->>N8N: POST /workflow/execute
    N8N->>Redis: LPUSH execution_queue
    Redis-->>N8N: Queue Position
    
    N8N->>PG: SELECT credentials
    PG-->>N8N: Credentials Data
    
    N8N->>N8N: Execute Nodes
    N8N->>FS: Write execution logs
    
    N8N->>Redis: SET execution:status
    N8N->>PG: INSERT execution_data
    
    N8N-->>Browser: Execution Complete
    Browser-->>Dev: Show Results
```

### Data Persistence Flow

```mermaid
graph TD
    A[User Action] --> B{Action Type?}
    
    B -->|Create/Edit Workflow| C[n8n Application]
    B -->|Save Credentials| C
    B -->|Execute Workflow| D[Execution Engine]
    
    C --> E[PostgreSQL Database]
    E --> F[./data/postgres/]
    
    D --> G[Redis Queue]
    G --> H[./data/redis/]
    
    D --> I[Execution Results]
    I --> E
    
    D --> J[File Operations]
    J --> K[./data/files/]
    
    C --> L[n8n Settings]
    L --> M[./data/n8n/]
    
    style A fill:#4caf50,color:#fff
    style C fill:#1e88e5,color:#fff
    style D fill:#1e88e5,color:#fff
    style E fill:#336791,color:#fff
    style G fill:#dc382d,color:#fff
    style F fill:#ffa726,color:#000
    style H fill:#ffa726,color:#000
    style K fill:#ffa726,color:#000
    style M fill:#ffa726,color:#000
```

---

## Resource Management

### CPU Allocation

```mermaid
pie title CPU Core Allocation
    "n8n Maximum (4 cores)" : 4
    "PostgreSQL (shared)" : 2
    "Redis (shared)" : 1
    "System Reserved" : 1
```

### Memory Allocation

```mermaid
pie title Memory Distribution
    "n8n Limit (4GB)" : 4096
    "PostgreSQL (estimated 1GB)" : 1024
    "Redis (estimated 512MB)" : 512
    "System Reserved" : 2048
```

### Resource Monitoring

```mermaid
graph TD
    A[Docker Stats] --> B{Monitor}
    B --> C[n8n Container]
    B --> D[PostgreSQL Container]
    B --> E[Redis Container]
    
    C --> F[CPU Usage]
    C --> G[Memory Usage]
    C --> H[Network I/O]
    
    D --> I[CPU Usage]
    D --> J[Memory Usage]
    D --> K[Disk I/O]
    
    E --> L[CPU Usage]
    E --> M[Memory Usage]
    E --> N[Network I/O]
    
    F --> O{Alert if > 80%}
    G --> P{Alert if > 3.5GB}
    J --> Q{Alert if > 900MB}
    
    style A fill:#4caf50,color:#fff
    style O fill:#f44336,color:#fff
    style P fill:#f44336,color:#fff
    style Q fill:#f44336,color:#fff
```

---

## Network Architecture

### Container Network

```mermaid
graph TB
    subgraph "Host Network"
        HOST[Host Machine<br/>localhost]
    end
    
    subgraph "Docker Bridge Network"
        N8N[n8n:5678]
        PG[postgres:5432]
        REDIS[redis:6379]
    end
    
    subgraph "External Access"
        BROWSER[Browser]
        PGADMIN[pgAdmin/DBeaver]
        REDISINS[RedisInsight]
    end
    
    BROWSER -->|:5678| HOST
    PGADMIN -->|:5432| HOST
    REDISINS -->|:6379| HOST
    
    HOST -->|port mapping| N8N
    HOST -->|port mapping| PG
    HOST -->|port mapping| REDIS
    
    N8N -->|internal DNS| PG
    N8N -->|internal DNS| REDIS
    
    style HOST fill:#4caf50,color:#fff
    style N8N fill:#1e88e5,color:#fff
    style PG fill:#336791,color:#fff
    style REDIS fill:#dc382d,color:#fff
```

### Port Mapping

```mermaid
graph LR
    subgraph "Host Ports"
        HP1[5678]
        HP2[5432]
        HP3[6379]
    end
    
    subgraph "Container Ports"
        CP1[5678<br/>n8n]
        CP2[5432<br/>PostgreSQL]
        CP3[6379<br/>Redis]
    end
    
    HP1 -->|mapped| CP1
    HP2 -->|mapped| CP2
    HP3 -->|mapped| CP3
    
    style HP1 fill:#1e88e5,color:#fff
    style HP2 fill:#336791,color:#fff
    style HP3 fill:#dc382d,color:#fff
    style CP1 fill:#42a5f5,color:#fff
    style CP2 fill:#5e92b3,color:#fff
    style CP3 fill:#e57373,color:#fff
```

---

## Deployment Architecture

### Container Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created: docker compose up
    Created --> Starting: Initialize
    Starting --> HealthCheck: Start Services
    
    HealthCheck --> PostgresCheck: Check PostgreSQL
    PostgresCheck --> RedisCheck: PostgreSQL Healthy
    RedisCheck --> n8nStart: Redis Healthy
    n8nStart --> Running: n8n Started
    
    Running --> Running: Normal Operation
    Running --> Restarting: Manual Restart
    Restarting --> HealthCheck
    
    Running --> Stopping: docker compose down
    Stopping --> Stopped
    Stopped --> [*]
    
    note right of PostgresCheck
        Healthcheck: pg_isready
        Interval: 5s
        Retries: 10
    end note
    
    note right of RedisCheck
        Healthcheck: redis-cli ping
        Interval: 5s
        Retries: 10
    end note
```

### Dependency Graph

```mermaid
graph TD
    START[docker compose up] --> PG_START[Start PostgreSQL]
    START --> REDIS_START[Start Redis]
    
    PG_START --> PG_HEALTH{PostgreSQL<br/>Healthy?}
    REDIS_START --> REDIS_HEALTH{Redis<br/>Healthy?}
    
    PG_HEALTH -->|Yes| WAIT
    PG_HEALTH -->|No| PG_RETRY[Wait 5s]
    PG_RETRY --> PG_HEALTH
    
    REDIS_HEALTH -->|Yes| WAIT
    REDIS_HEALTH -->|No| REDIS_RETRY[Wait 5s]
    REDIS_RETRY --> REDIS_HEALTH
    
    WAIT[Wait for Dependencies] --> CHECK{Both Healthy?}
    CHECK -->|Yes| N8N_START[Start n8n]
    CHECK -->|No| WAIT
    
    N8N_START --> N8N_HEALTH{n8n<br/>Healthy?}
    N8N_HEALTH -->|Yes| READY[All Services Ready]
    N8N_HEALTH -->|No| N8N_RETRY[Wait 30s]
    N8N_RETRY --> N8N_HEALTH
    
    READY --> RUNNING[System Running]
    
    style START fill:#4caf50,color:#fff
    style READY fill:#4caf50,color:#fff
    style RUNNING fill:#4caf50,color:#fff
    style PG_START fill:#336791,color:#fff
    style REDIS_START fill:#dc382d,color:#fff
    style N8N_START fill:#1e88e5,color:#fff
```

---

## Data Persistence

### Volume Structure

```mermaid
graph TD
    ROOT[./data/]
    
    ROOT --> PG[postgres/]
    ROOT --> REDIS[redis/]
    ROOT --> N8N[n8n/]
    ROOT --> FILES[files/]
    
    PG --> PG1[base/]
    PG --> PG2[pg_wal/]
    PG --> PG3[pg_stat/]
    
    REDIS --> REDIS1[appendonly.aof]
    REDIS --> REDIS2[dump.rdb]
    
    N8N --> N8N1[database.sqlite]
    N8N --> N8N2[.config/]
    N8N --> N8N3[.cache/]
    
    FILES --> FILES1[uploads/]
    FILES --> FILES2[downloads/]
    
    style ROOT fill:#ffa726,color:#000
    style PG fill:#336791,color:#fff
    style REDIS fill:#dc382d,color:#fff
    style N8N fill:#1e88e5,color:#fff
    style FILES fill:#66bb6a,color:#fff
```

### Backup Strategy

```mermaid
graph LR
    subgraph "Data Sources"
        A[./data/postgres/]
        B[./data/redis/]
        C[./data/n8n/]
        D[./data/files/]
    end
    
    subgraph "Backup Methods"
        E[Folder Copy<br/>tar czf]
        F[PostgreSQL Dump<br/>pg_dump]
        G[Redis Snapshot<br/>BGSAVE]
    end
    
    subgraph "Backup Storage"
        H[Local Backup<br/>n8n-backup.tar.gz]
        I[SQL Dump<br/>n8n-backup.sql]
        J[Cloud Storage<br/>S3/Google Drive]
    end
    
    A --> E
    B --> E
    C --> E
    D --> E
    
    A --> F
    B --> G
    
    E --> H
    F --> I
    G --> H
    
    H --> J
    I --> J
    
    style A fill:#336791,color:#fff
    style B fill:#dc382d,color:#fff
    style C fill:#1e88e5,color:#fff
    style D fill:#66bb6a,color:#fff
    style H fill:#ffa726,color:#000
    style I fill:#ffa726,color:#000
    style J fill:#ab47bc,color:#fff
```

### Data Restore Flow

```mermaid
sequenceDiagram
    actor Admin as Administrator
    participant Backup as Backup Files
    participant Docker as Docker Compose
    participant PG as PostgreSQL
    participant Redis as Redis
    participant N8N as n8n
    
    Admin->>Docker: docker compose down
    Docker->>N8N: Stop n8n
    Docker->>Redis: Stop Redis
    Docker->>PG: Stop PostgreSQL
    
    Admin->>Backup: Extract backup files
    Backup->>PG: Restore ./data/postgres/
    Backup->>Redis: Restore ./data/redis/
    Backup->>N8N: Restore ./data/n8n/
    
    Admin->>Docker: docker compose up -d
    Docker->>PG: Start PostgreSQL
    Docker->>Redis: Start Redis
    Docker->>N8N: Start n8n
    
    N8N->>PG: Verify Data
    N8N->>Redis: Verify Data
    N8N-->>Admin: Restore Complete
```

---

## Development vs Production

### Architecture Comparison

```mermaid
graph TB
    subgraph "Development (Current Setup)"
        D1[n8n Single Instance]
        D2[PostgreSQL<br/>Port Exposed]
        D3[Redis<br/>Port Exposed]
        D4[Bind Mounts<br/>./data/]
        
        D1 --> D2
        D1 --> D3
        D1 -.-> D4
    end
    
    subgraph "Production (Recommended)"
        P1[n8n Main]
        P2[n8n Worker 1]
        P3[n8n Worker 2]
        P4[PostgreSQL<br/>Internal Only]
        P5[Redis<br/>Queue Mode]
        P6[Named Volumes]
        
        P1 --> P4
        P1 --> P5
        P2 --> P4
        P2 --> P5
        P3 --> P4
        P3 --> P5
        P1 -.-> P6
    end
    
    style D1 fill:#1e88e5,color:#fff
    style P1 fill:#1e88e5,color:#fff
    style P2 fill:#42a5f5,color:#fff
    style P3 fill:#42a5f5,color:#fff
```

### Feature Comparison

| Feature | Development | Production |
|---------|-------------|------------|
| **Restart Policy** | `no` (manual) | `always` |
| **Port Exposure** | All ports exposed | Only n8n |
| **Logging** | Debug (verbose) | Info (minimal) |
| **Queue Mode** | Disabled | Enabled |
| **Workers** | None | Multiple |
| **Security** | Permissive | Strict |
| **Resource Limits** | 4 cores / 4GB | Configurable |
| **Data Volumes** | Bind mounts | Named volumes |
| **Function Nodes** | Full access | Restricted |
| **Execution Timeout** | 10 min - 2 hours | 5 min - 1 hour |

---

## Security Architecture

### Development Security Model

```mermaid
graph TD
    A[Developer Access] --> B[localhost:5678]
    A --> C[localhost:5432]
    A --> D[localhost:6379]
    
    B --> E[n8n UI]
    E --> F{Authentication}
    F -->|Valid| G[Access Granted]
    F -->|Invalid| H[Access Denied]
    
    C --> I[PostgreSQL]
    I --> J{Password Auth}
    
    D --> K[Redis]
    K --> L{Password Auth}
    
    G --> M[Full Access<br/>• Workflows<br/>• Credentials<br/>• Settings]
    
    style A fill:#4caf50,color:#fff
    style F fill:#ff9800,color:#fff
    style J fill:#ff9800,color:#fff
    style L fill:#ff9800,color:#fff
    style G fill:#4caf50,color:#fff
    style H fill:#f44336,color:#fff
```

### Production Security Model

```mermaid
graph TD
    A[Internet] --> B[Reverse Proxy<br/>Nginx/Traefik]
    B --> C{HTTPS/TLS}
    C -->|Valid| D[n8n:5678]
    C -->|Invalid| E[403 Forbidden]
    
    D --> F{Authentication}
    F -->|Valid| G[Access Granted]
    F -->|Invalid| H[401 Unauthorized]
    
    G --> I[Internal Network]
    I --> J[PostgreSQL<br/>No External Access]
    I --> K[Redis<br/>No External Access]
    
    style A fill:#f44336,color:#fff
    style B fill:#ff9800,color:#fff
    style C fill:#ff9800,color:#fff
    style D fill:#1e88e5,color:#fff
    style G fill:#4caf50,color:#fff
    style E fill:#f44336,color:#fff
    style H fill:#f44336,color:#fff
    style J fill:#336791,color:#fff
    style K fill:#dc382d,color:#fff
```

---

## Performance Optimization

### Caching Strategy

```mermaid
graph LR
    A[Request] --> B{Cache Check}
    B -->|Hit| C[Return from Redis]
    B -->|Miss| D[Query PostgreSQL]
    D --> E[Store in Redis]
    E --> F[Return Result]
    C --> G[Fast Response]
    F --> G
    
    style B fill:#ff9800,color:#fff
    style C fill:#4caf50,color:#fff
    style D fill:#336791,color:#fff
    style E fill:#dc382d,color:#fff
```

### Query Optimization

```mermaid
graph TD
    A[Database Query] --> B{Index Available?}
    B -->|Yes| C[Use Index]
    B -->|No| D[Full Table Scan]
    
    C --> E[Fast Query<br/>< 10ms]
    D --> F[Slow Query<br/>> 100ms]
    
    F --> G[Add Index]
    G --> C
    
    style C fill:#4caf50,color:#fff
    style D fill:#f44336,color:#fff
    style E fill:#4caf50,color:#fff
    style F fill:#f44336,color:#fff
```

---

## Monitoring & Observability

### Health Check Flow

```mermaid
graph TD
    START[Health Check Timer] --> CHECK_PG{PostgreSQL<br/>pg_isready}
    CHECK_PG -->|Success| CHECK_REDIS{Redis<br/>ping}
    CHECK_PG -->|Fail| ALERT_PG[Alert: PG Down]
    
    CHECK_REDIS -->|Success| CHECK_N8N{n8n<br/>/healthz}
    CHECK_REDIS -->|Fail| ALERT_REDIS[Alert: Redis Down]
    
    CHECK_N8N -->|Success| HEALTHY[All Services Healthy]
    CHECK_N8N -->|Fail| ALERT_N8N[Alert: n8n Down]
    
    HEALTHY --> START
    
    style HEALTHY fill:#4caf50,color:#fff
    style ALERT_PG fill:#f44336,color:#fff
    style ALERT_REDIS fill:#f44336,color:#fff
    style ALERT_N8N fill:#f44336,color:#fff
```

---

## Conclusion

Arsitektur ini dirancang khusus untuk **local development** dengan fokus pada:

- ✅ **Developer Experience**: Easy debugging & monitoring
- ✅ **Data Accessibility**: Exposed ports untuk tools eksternal
- ✅ **Data Persistence**: Bind mounts untuk easy backup
- ✅ **Resource Control**: Limits untuk prevent system overload
- ✅ **Security**: Password protected services
- ✅ **Scalability**: Ready untuk production upgrade

Untuk production deployment, pertimbangkan:
- 🔄 Queue mode dengan multiple workers
- 🔒 Internal network (no exposed ports)
- 📦 Named volumes dengan backup automation
- 🚀 Load balancing dengan reverse proxy
- 📊 Monitoring dengan Prometheus/Grafana
- 🔐 SSL/TLS dengan Let's Encrypt

---

**Last Updated**: 2025-11-10
**Version**: 1.0.0
**Maintainer**: Development Team
