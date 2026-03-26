# n8n Visual Guide - Diagram ASCII

Diagram yang langsung bisa dilihat dan dipahami tanpa perlu tool apapun!

---

## 🏗️ 1. ARSITEKTUR SISTEM (Gambaran Keseluruhan)

```
┌─────────────────────────────────────────────────────────────────┐
│                         KOMPUTER KAMU                           │
│                                                                 │
│  👤 Developer                                                   │
│   │                                                             │
│   │ Browser: http://localhost:5678                             │
│   │                                                             │
│   ▼                                                             │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                     n8n Application                       │  │
│  │                     Port: 5678                            │  │
│  │  ┌────────────────────────────────────────────────────┐  │  │
│  │  │  • Development Mode                                │  │  │
│  │  │  • Debug Logging                                   │  │  │
│  │  │  • Extended Timeouts (10 min - 2 jam)             │  │  │
│  │  │  • Full Function Node Access                       │  │  │
│  │  │  • Resource: 4 CPU cores, 4GB RAM                 │  │  │
│  │  └────────────────────────────────────────────────────┘  │  │
│  └──────────────────┬───────────────────┬───────────────────┘  │
│                     │                   │                       │
│                     ▼                   ▼                       │
│         ┌─────────────────────┐  ┌──────────────────┐          │
│         │   PostgreSQL        │  │     Redis        │          │
│         │   Port: 5432        │  │   Port: 6379     │          │
│         │  ┌───────────────┐  │  │  ┌────────────┐  │          │
│         │  │ • Database    │  │  │  │ • Cache    │  │          │
│         │  │ • Workflows   │  │  │  │ • Queue    │  │          │
│         │  │ • Credentials │  │  │  │ • Session  │  │          │
│         │  │ • Executions  │  │  │  └────────────┘  │          │
│         │  └───────────────┘  │  └──────────────────┘          │
│         └──────────┬──────────┘           │                    │
│                    │                      │                    │
│                    ▼                      ▼                    │
│         ┌─────────────────────┐  ┌──────────────────┐          │
│         │  ./data/postgres/   │  │  ./data/redis/   │          │
│         │  📁 Database files  │  │  📁 Cache files  │          │
│         └─────────────────────┘  └──────────────────┘          │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              ./data/ (Persistent Storage)                │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │  │
│  │  │ postgres │  │  redis   │  │   n8n    │  │  files  │ │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🔄 2. ALUR KERJA (Workflow Execution)

```
Step 1: Create Workflow
─────────────────────────
   👤 Developer
    │
    │ 1. Buka browser
    ▼
   🌐 http://localhost:5678
    │
    │ 2. Buat workflow baru
    ▼
   [Create Workflow Form]
    │
    │ 3. Tambah nodes
    │    (Trigger → Action → Action)
    ▼
   💾 Save


Step 2: Execute Workflow
─────────────────────────
   👤 Developer
    │
    │ 4. Klik "Execute"
    ▼
   🚀 n8n Application
    │
    ├──► 5. Fetch workflow data
    │         │
    │         ▼
    │    🗄️ PostgreSQL
    │         │
    │         │ Return: workflow definition,
    │         │         credentials, settings
    │         │
    ├────────┘
    │
    ├──► 6. Queue execution
    │         │
    │         ▼
    │    ⚡ Redis
    │         │
    │         │ Store: execution queue,
    │         │        temporary data
    │         │
    ├────────┘
    │
    │ 7. Process each node
    ├──► Node 1: Trigger (Email received)
    │     └─► ✅ Success
    │
    ├──► Node 2: Transform data
    │     └─► ✅ Success
    │
    ├──► Node 3: Send to webhook
    │     └─► ✅ Success
    │
    │ 8. Save results
    ├──► PostgreSQL (execution history)
    ├──► Redis (cache results)
    │
    ▼
   ✅ Workflow Complete!
    │
    └──► 9. Show results to user
```

---

## 🌐 3. NETWORK & PORTS (Port Mapping)

```
┌────────────────────────────────────────────────────────────────┐
│                      HOST MACHINE (localhost)                  │
│                                                                │
│                                                                │
│  🌐 Browser              🔧 pgAdmin           🔧 RedisInsight  │
│   │                       │                    │              │
│   │ Port 5678            │ Port 5432          │ Port 6379    │
│   │                       │                    │              │
│   ▼                       ▼                    ▼              │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │              Docker Bridge Network                      │  │
│  │                                                         │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │  │
│  │  │   n8n:5678   │  │postgres:5432 │  │ redis:6379   │ │  │
│  │  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘ │  │
│  │         │                 │                 │         │  │
│  │         │                 │                 │         │  │
│  │         └────────┬────────┴────────┬────────┘         │  │
│  │                  │                 │                  │  │
│  │                  │  Internal DNS:  │                  │  │
│  │                  │  - postgres     │                  │  │
│  │                  │  - redis        │                  │  │
│  │                  │  - n8n          │                  │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                                │
│  Port Mapping:                                                │
│  ┌──────────────────────────────────────────────────────┐    │
│  │  localhost:5678  ──────────►  n8n:5678             │    │
│  │  localhost:5432  ──────────►  postgres:5432        │    │
│  │  localhost:6379  ──────────►  redis:6379           │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                                │
└────────────────────────────────────────────────────────────────┘

Akses dari browser:
  http://localhost:5678  ───► n8n Web UI

Akses dari pgAdmin/DBeaver:
  Host: localhost
  Port: 5432             ───► PostgreSQL Database

Akses dari RedisInsight:
  Host: localhost
  Port: 6379             ───► Redis Cache
```

---

## 🚀 4. STARTUP SEQUENCE (Urutan Nyala)

```
                   🎬 docker compose up -d
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
     PostgreSQL         Redis          (waiting)
          │                │
          │ Initialize     │ Initialize
          ▼                ▼
    ┌──────────┐      ┌──────────┐
    │ Starting │      │ Starting │
    └────┬─────┘      └────┬─────┘
         │                 │
         │ Healthcheck     │ Healthcheck
         │ pg_isready      │ redis-cli ping
         ▼                 ▼
    ┌──────────┐      ┌──────────┐
    │  Retry   │      │  Retry   │
    │  10x     │      │  10x     │
    │  (5s)    │      │  (5s)    │
    └────┬─────┘      └────┬─────┘
         │                 │
         ▼                 ▼
    ┌──────────┐      ┌──────────┐
    │  Ready!  │      │  Ready!  │
    │    ✅    │      │    ✅    │
    └────┬─────┘      └────┬─────┘
         │                 │
         └────────┬────────┘
                  │
                  │ Both services healthy
                  ▼
            ┌───────────┐
            │  Start    │
            │   n8n     │
            └─────┬─────┘
                  │
                  │ Connect to:
                  │ - PostgreSQL
                  │ - Redis
                  ▼
            ┌───────────┐
            │ n8n Ready │
            │     ✅    │
            └─────┬─────┘
                  │
                  ▼
        ✨ System Running! ✨
        
        Access: http://localhost:5678

Timeline:
─────────────────────────────────────────────────►
0s      5s       10s      15s      20s      30s
│       │        │        │        │        │
Start   PG OK    Redis OK n8n      n8n      Ready
                          Start    Healthy  
```

---

## 📁 5. STRUKTUR DATA (Folder Structure)

```
/home/fajarsiagian/docker-apps/n8n/
│
├── 📄 compose.yaml              (Docker Compose configuration)
├── 📄 compose.production.yaml   (Production configuration)
├── 📄 .env                      (Environment variables - PRIVATE)
├── 📄 .env.example              (Environment template)
├── 📄 .gitignore                (Git ignore rules)
├── 📄 README.md                 (Main documentation)
├── 📄 ARCHITECTURE.md           (Technical architecture)
├── 📄 DIAGRAMS.md               (Visual diagrams)
├── 📄 DIAGRAM-SIMPLE.md         (Simple diagrams)
└── 📄 VISUAL-GUIDE.md           (This file!)
│
└── 📁 data/                     (Persistent data - NOT in git)
    │
    ├── 📁 postgres/             (PostgreSQL data directory)
    │   ├── 📁 base/             (Database tables)
    │   ├── 📁 global/           (Global tables)
    │   ├── 📁 pg_wal/           (Write-ahead logs)
    │   ├── 📁 pg_stat/          (Statistics)
    │   └── 📄 postgresql.conf   (Config file)
    │
    ├── 📁 redis/                (Redis data directory)
    │   ├── 📄 appendonly.aof    (Append-only file)
    │   └── 📄 dump.rdb          (Snapshot file)
    │
    ├── 📁 n8n/                  (n8n data directory)
    │   ├── 📁 .config/          (Configuration)
    │   ├── 📁 .cache/           (Cache files)
    │   └── 📄 config            (User settings)
    │
    └── 📁 files/                (Uploaded files)
        ├── 📁 uploads/          (User uploads)
        └── 📁 downloads/        (Generated files)


Ukuran estimasi:
─────────────────
./data/postgres/  ───► ~100MB - 2GB  (tergantung workflows)
./data/redis/     ───► ~10MB - 500MB (temporary data)
./data/n8n/       ───► ~10MB - 100MB (config & cache)
./data/files/     ───► ~10MB - 1GB+  (uploaded files)
```

---

## 💾 6. BACKUP & RESTORE (Simpel)

```
                    BACKUP PROCESS
                    ──────────────

Step 1: Stop services (optional, tapi lebih aman)
┌────────────────────────────────────────────────┐
│  $ docker compose down                         │
└────────────────────────────────────────────────┘
                      │
                      ▼
Step 2: Compress data folder
┌────────────────────────────────────────────────┐
│  $ tar czf backup.tar.gz data/                 │
│                                                │
│  📁 data/                                      │
│   ├── postgres/  ──┐                          │
│   ├── redis/     ──┤──► 📦 backup.tar.gz     │
│   ├── n8n/       ──┤                          │
│   └── files/     ──┘                          │
└────────────────────────────────────────────────┘
                      │
                      ▼
Step 3: Upload ke cloud
┌────────────────────────────────────────────────┐
│                                                │
│  📦 backup.tar.gz ──────► ☁️ Google Drive    │
│                     or                         │
│                     ──────► ☁️ Dropbox        │
│                     or                         │
│                     ──────► ☁️ OneDrive       │
│                                                │
└────────────────────────────────────────────────┘


                    RESTORE PROCESS
                    ───────────────

Step 1: Download backup
┌────────────────────────────────────────────────┐
│  ☁️ Cloud Storage ──────► 📦 backup.tar.gz    │
└────────────────────────────────────────────────┘
                      │
                      ▼
Step 2: Stop services
┌────────────────────────────────────────────────┐
│  $ docker compose down                         │
└────────────────────────────────────────────────┘
                      │
                      ▼
Step 3: Remove old data (HATI-HATI!)
┌────────────────────────────────────────────────┐
│  $ rm -rf data/                                │
└────────────────────────────────────────────────┘
                      │
                      ▼
Step 4: Extract backup
┌────────────────────────────────────────────────┐
│  $ tar xzf backup.tar.gz                       │
│                                                │
│  📦 backup.tar.gz ──┐                         │
│                     ├──► 📁 data/postgres/    │
│                     ├──► 📁 data/redis/       │
│                     ├──► 📁 data/n8n/         │
│                     └──► 📁 data/files/       │
└────────────────────────────────────────────────┘
                      │
                      ▼
Step 5: Start services
┌────────────────────────────────────────────────┐
│  $ docker compose up -d                        │
└────────────────────────────────────────────────┘
                      │
                      ▼
                 ✅ Restored!
```

---

## 🔒 7. SECURITY LAYERS (Keamanan)

```
┌─────────────────────────────────────────────────────────────┐
│                    SECURITY LAYERS                          │
│                                                             │
│  Layer 1: User Authentication                               │
│  ┌────────────────────────────────────────────────────┐    │
│  │  👤 User ──► 🔐 Login Form ──► ✅ Authenticated   │    │
│  │                    │                                │    │
│  │                    │ Invalid                        │    │
│  │                    └──────────► 🚫 Access Denied   │    │
│  └────────────────────────────────────────────────────┘    │
│                          │                                  │
│                          ▼                                  │
│  Layer 2: Application Layer                                 │
│  ┌────────────────────────────────────────────────────┐    │
│  │              🚀 n8n Application                     │    │
│  │  ┌──────────────────────────────────────────────┐  │    │
│  │  │  • Session management                        │  │    │
│  │  │  • CSRF protection                           │  │    │
│  │  │  • Input validation                          │  │    │
│  │  │  • Encryption key: N8N_ENCRYPTION_KEY        │  │    │
│  │  └──────────────────────────────────────────────┘  │    │
│  └────────────────────────────────────────────────────┘    │
│                          │                                  │
│            ┌─────────────┴─────────────┐                   │
│            ▼                           ▼                   │
│  Layer 3: Database Security  Layer 4: Cache Security       │
│  ┌───────────────────────┐  ┌──────────────────────┐      │
│  │   🗄️ PostgreSQL      │  │   ⚡ Redis           │      │
│  │                       │  │                      │      │
│  │  • Password: ******   │  │  • Password: ******  │      │
│  │  • Internal only      │  │  • Internal only     │      │
│  │  • Port 5432 (dev)    │  │  • Port 6379 (dev)   │      │
│  └───────────────────────┘  └──────────────────────┘      │
│            │                           │                   │
│            └─────────────┬─────────────┘                   │
│                          ▼                                  │
│  Layer 5: Data Encryption                                   │
│  ┌────────────────────────────────────────────────────┐    │
│  │            💾 Encrypted Storage                     │    │
│  │  ┌──────────────────────────────────────────────┐  │    │
│  │  │  • Credentials encrypted at rest             │  │    │
│  │  │  • SSL/TLS for connections (production)      │  │    │
│  │  │  • File permissions enforced                 │  │    │
│  │  └──────────────────────────────────────────────┘  │    │
│  └────────────────────────────────────────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘

Password Protection:
────────────────────
✅ n8n          → Login credentials (set on first use)
✅ PostgreSQL   → POSTGRES_PASSWORD in .env
✅ Redis        → REDIS_PASSWORD in .env
✅ Credentials  → N8N_ENCRYPTION_KEY in .env
```

---

## ⚡ 8. RESOURCE USAGE (Penggunaan CPU & Memory)

```
┌─────────────────────────────────────────────────────────────┐
│              KOMPUTER KAMU (Example: 8 cores, 16GB)         │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                CPU Usage (8 cores total)            │   │
│  │                                                     │   │
│  │  n8n:        ████████░░░░░░░░  4 cores max         │   │
│  │  PostgreSQL: ██░░░░░░░░░░░░░░  ~1 core             │   │
│  │  Redis:      █░░░░░░░░░░░░░░░  ~0.5 core           │   │
│  │  System:     ██░░░░░░░░░░░░░░  ~2.5 cores          │   │
│  │                                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │            Memory Usage (16GB total)                │   │
│  │                                                     │   │
│  │  n8n:        ████████████░░░░  4GB max              │   │
│  │  PostgreSQL: ████░░░░░░░░░░░░  ~1GB                │   │
│  │  Redis:      ██░░░░░░░░░░░░░░  ~512MB              │   │
│  │  System:     ████████████████  ~10.5GB             │   │
│  │                                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Resource Limits (configured):                             │
│  ─────────────────────────────                             │
│  n8n:                                                       │
│    CPU:    0.25 - 4.0 cores                                │
│    Memory: 256MB - 4GB                                     │
│                                                             │
│  PostgreSQL: (shared, no limit)                            │
│  Redis:      (shared, no limit)                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘

Monitoring Command:
───────────────────
$ docker stats

NAME          CPU %   MEM USAGE / LIMIT   MEM %   NET I/O
n8n           15%     1.2GiB / 4GiB       30%     100MB / 50MB
n8n-postgres  5%      800MiB / unlimited  5%      50MB / 100MB
n8n-redis     2%      300MiB / unlimited  2%      10MB / 10MB
```

---

## 🔄 9. DATA FLOW (Complete Workflow)

```
                  USER CREATES WORKFLOW
                  ═════════════════════

   👤 Developer
    │
    │ 1. Open browser
    ▼
   ┌──────────────────────────────────┐
   │  Browser: localhost:5678         │
   │  ┌────────────────────────────┐  │
   │  │  n8n Web UI                │  │
   │  │  - Drag & drop nodes       │  │
   │  │  - Configure settings      │  │
   │  │  - Set credentials         │  │
   │  └────────────────────────────┘  │
   └──────────────┬───────────────────┘
                  │ 2. Save workflow
                  ▼
   ┌─────────────────────────────────────────────┐
   │          🚀 n8n Backend                     │
   │  ┌───────────────────────────────────────┐  │
   │  │  Validate workflow:                   │  │
   │  │  ✅ Check nodes                       │  │
   │  │  ✅ Check connections                 │  │
   │  │  ✅ Validate credentials              │  │
   │  └───────────────────────────────────────┘  │
   └─────────────┬───────────────────────────────┘
                 │ 3. Encrypt & save
                 ▼
   ┌─────────────────────────────────────────────┐
   │        🗄️ PostgreSQL Database              │
   │  ┌───────────────────────────────────────┐  │
   │  │  workflows table:                     │  │
   │  │  - id: 123                            │  │
   │  │  - name: "My Automation"              │  │
   │  │  - nodes: [...]                       │  │
   │  │  - connections: [...]                 │  │
   │  │                                       │  │
   │  │  credentials table (encrypted):       │  │
   │  │  - id: 456                            │  │
   │  │  - type: "gmail"                      │  │
   │  │  - data: "******" (encrypted)         │  │
   │  └───────────────────────────────────────┘  │
   └─────────────────────────────────────────────┘


                 USER EXECUTES WORKFLOW
                 ══════════════════════

   👤 Developer clicks "Execute"
    │
    ▼
   🚀 n8n Backend
    │
    ├─► 4. Fetch workflow & credentials from PostgreSQL
    │
    ├─► 5. Queue execution in Redis
    │        │
    │        ▼
    │   ┌─────────────────────────────────┐
    │   │  ⚡ Redis Queue                 │
    │   │  execution_123: {              │
    │   │    status: "pending",          │
    │   │    workflow_id: 123,           │
    │   │    started_at: timestamp       │
    │   │  }                             │
    │   └─────────────────────────────────┘
    │
    ├─► 6. Execute nodes sequentially
    │    │
    │    ├─► Node 1: Gmail Trigger
    │    │    └─► Fetch new emails
    │    │         └─► Output: 3 emails
    │    │
    │    ├─► Node 2: Filter
    │    │    └─► Filter by subject
    │    │         └─► Output: 1 email
    │    │
    │    └─► Node 3: Send to Slack
    │         └─► Post message
    │              └─► Output: Success!
    │
    ├─► 7. Update Redis cache
    │        │
    │        ▼
    │   ┌─────────────────────────────────┐
    │   │  execution_123: {              │
    │   │    status: "success",          │
    │   │    finished_at: timestamp,     │
    │   │    result: {...}               │
    │   │  }                             │
    │   └─────────────────────────────────┘
    │
    └─► 8. Save execution history to PostgreSQL
             │
             ▼
        ┌─────────────────────────────────┐
        │  executions table:              │
        │  - id: 789                      │
        │  - workflow_id: 123             │
        │  - status: "success"            │
        │  - started_at: timestamp        │
        │  - finished_at: timestamp       │
        │  - data: {...}                  │
        └─────────────────────────────────┘
             │
             ▼
        👤 User sees result in browser ✅
```

---

## 🆚 10. DEVELOPMENT vs PRODUCTION

```
╔═══════════════════════════════════════════════════════════════╗
║                   DEVELOPMENT (Current Setup)                 ║
╚═══════════════════════════════════════════════════════════════╝

  ┌──────────────────────────────────────────────────────────┐
  │  🚀 n8n (Single Instance)                                │
  │  ┌────────────────────────────────────────────────────┐  │
  │  │  ✅ Debug logging (verbose)                        │  │
  │  │  ✅ Ports exposed (5432, 6379, 5678)               │  │
  │  │  ✅ Manual restart (no auto-restart)               │  │
  │  │  ✅ Bind mounts (./data/)                          │  │
  │  │  ✅ Extended timeouts (10 min - 2 hours)           │  │
  │  │  ✅ Full function node access                      │  │
  │  │  ✅ Save all executions (for debugging)            │  │
  │  └────────────────────────────────────────────────────┘  │
  └─────────────┬────────────────┬───────────────────────────┘
                │                │
                ▼                ▼
        ┌──────────────┐  ┌──────────────┐
        │ PostgreSQL   │  │    Redis     │
        │ (exposed)    │  │  (exposed)   │
        └──────────────┘  └──────────────┘

  Best for:
  • Local development
  • Testing workflows
  • Learning n8n
  • 1-2 users
  • Easy debugging


╔═══════════════════════════════════════════════════════════════╗
║                 PRODUCTION (Upgrade Path)                     ║
╚═══════════════════════════════════════════════════════════════╝

                    Load Balancer
                          │
          ┌───────────────┼───────────────┐
          │               │               │
          ▼               ▼               ▼
  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
  │  n8n Main    │  │ n8n Worker 1 │  │ n8n Worker 2 │
  │  ┌────────┐  │  │  ┌────────┐  │  │  ┌────────┐  │
  │  │ Queue  │  │  │  │Execute │  │  │  │Execute │  │
  │  │ Mode   │  │  │  │Jobs    │  │  │  │Jobs    │  │
  │  └────────┘  │  │  └────────┘  │  │  └────────┘  │
  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘
         │                 │                 │
         └────────┬────────┴────────┬────────┘
                  │                 │
                  ▼                 ▼
          ┌──────────────┐  ┌──────────────┐
          │ PostgreSQL   │  │    Redis     │
          │ (internal)   │  │  (internal)  │
          └──────────────┘  └──────────────┘

  ┌────────────────────────────────────────────────────┐
  │  ✅ Queue mode enabled                             │
  │  ✅ Multiple workers (scalable)                    │
  │  ✅ Auto-restart (always)                          │
  │  ✅ Internal network (no exposed ports)            │
  │  ✅ SSL/HTTPS with reverse proxy                   │
  │  ✅ Named volumes (docker managed)                 │
  │  ✅ Restricted function nodes                      │
  │  ✅ Save errors only (performance)                 │
  └────────────────────────────────────────────────────┘

  Best for:
  • Production server
  • 10+ concurrent users
  • Heavy workloads
  • 24/7 uptime
  • Auto-scaling
```

---

## 📊 11. MONITORING & HEALTH CHECKS

```
                     HEALTH CHECK SYSTEM
                     ═══════════════════

Timer: Every 30 seconds
  │
  ├──► Check PostgreSQL
  │     │
  │     ├─► Command: pg_isready -U n8n -d n8n
  │     │
  │     ├─► ✅ Ready    ──► Status: Healthy
  │     └─► ❌ Not ready ──► Status: Unhealthy
  │
  ├──► Check Redis
  │     │
  │     ├─► Command: redis-cli -a password ping
  │     │
  │     ├─► ✅ PONG     ──► Status: Healthy
  │     └─► ❌ No response ──► Status: Unhealthy
  │
  └──► Check n8n
        │
        ├─► HTTP GET: /healthz
        │
        ├─► ✅ 200 OK   ──► Status: Healthy
        └─► ❌ Error    ──► Status: Unhealthy


                   MONITORING COMMANDS
                   ═══════════════════

1. Check status:
   ┌──────────────────────────────────────────┐
   │  $ docker compose ps                     │
   │                                          │
   │  NAME          STATUS      HEALTH        │
   │  n8n           Up 5 min    healthy       │
   │  n8n-postgres  Up 5 min    healthy       │
   │  n8n-redis     Up 5 min    healthy       │
   └──────────────────────────────────────────┘

2. Watch logs:
   ┌──────────────────────────────────────────┐
   │  $ docker compose logs -f n8n            │
   │                                          │
   │  [INFO] n8n ready on port 5678          │
   │  [DEBUG] PostgreSQL connected            │
   │  [DEBUG] Redis connected                 │
   │  [INFO] Waiting for activation...        │
   └──────────────────────────────────────────┘

3. Monitor resources:
   ┌──────────────────────────────────────────┐
   │  $ docker stats                          │
   │                                          │
   │  CONTAINER    CPU %   MEM USAGE / LIMIT │
   │  n8n          15%    1.2GiB / 4GiB      │
   │  postgres     5%     800MiB / unlimited │
   │  redis        2%     300MiB / unlimited │
   └──────────────────────────────────────────┘
```

---

## 🚨 12. TROUBLESHOOTING FLOWCHART

```
                    ❌ MASALAH? ❌
                         │
                         ▼
        ┌────────────────────────────────┐
        │  Apa yang error?               │
        └─┬──────────┬─────────┬─────────┘
          │          │         │
          ▼          ▼         ▼
     n8n Error  PostgreSQL  Redis
                  Error      Error


═══════════════════════════════════════════════════════════
n8n Error
═══════════════════════════════════════════════════════════

❌ n8n tidak bisa diakses
  │
  ├─► Check: docker compose ps
  │    └─► Status: Exited?
  │         └─► Run: docker compose logs n8n
  │              └─► Error: Database connection failed
  │                   └─► Fix PostgreSQL first (lihat di bawah)
  │
  ├─► Check: curl http://localhost:5678/healthz
  │    └─► Connection refused?
  │         └─► Run: docker compose restart n8n
  │
  └─► Port sudah dipakai?
       └─► Run: sudo lsof -i :5678
            └─► Kill process atau ubah port di .env


═══════════════════════════════════════════════════════════
PostgreSQL Error
═══════════════════════════════════════════════════════════

❌ PostgreSQL tidak ready
  │
  ├─► Check: docker compose exec postgres pg_isready
  │    └─► Not accepting connections?
  │         └─► Run: docker compose logs postgres
  │              └─► Error: Permission denied?
  │                   └─► Run: sudo chown -R 999:999 data/postgres/
  │                        └─► Run: docker compose restart postgres
  │
  ├─► Can't connect from n8n?
  │    └─► Check .env:
  │         • POSTGRES_USER
  │         • POSTGRES_PASSWORD
  │         • POSTGRES_DB
  │         └─► Match with compose.yaml?
  │              └─► Yes? Restart: docker compose restart
  │
  └─► Disk full?
       └─► Run: df -h
            └─► Free space < 1GB?
                 └─► Clean: docker system prune -a


═══════════════════════════════════════════════════════════
Redis Error
═══════════════════════════════════════════════════════════

❌ Redis tidak ready
  │
  ├─► Check: docker compose exec redis redis-cli -a password ping
  │    └─► No response?
  │         └─► Run: docker compose logs redis
  │              └─► Error: Invalid password?
  │                   └─► Check .env: REDIS_PASSWORD
  │                        └─► Match with compose.yaml?
  │                             └─► Restart: docker compose restart redis
  │
  ├─► Memory issues?
  │    └─► Run: docker stats redis
  │         └─► Memory > 90%?
  │              └─► Run: docker compose exec redis redis-cli -a password FLUSHDB
  │
  └─► Port conflict?
       └─► Run: sudo lsof -i :6379
            └─► Kill process atau ubah port


═══════════════════════════════════════════════════════════
General Fixes
═══════════════════════════════════════════════════════════

🔧 Restart semua:
   docker compose down && docker compose up -d

🔧 Reset total (HAPUS DATA!):
   docker compose down -v
   rm -rf data/
   docker compose up -d

🔧 Lihat semua logs:
   docker compose logs

🔧 Check network:
   docker network inspect n8n_default
```

---

## ⚡ 13. QUICK COMMAND REFERENCE

```
╔═══════════════════════════════════════════════════════════╗
║              COMMAND CHEAT SHEET                          ║
╚═══════════════════════════════════════════════════════════╝

┌───────────────────────────────────────────────────────────┐
│  SETUP & START                                            │
├───────────────────────────────────────────────────────────┤
│  Copy environment:                                        │
│  $ cp .env.example .env                                   │
│                                                           │
│  Generate encryption key:                                 │
│  $ openssl rand -hex 16                                   │
│                                                           │
│  Start services:                                          │
│  $ docker compose up -d                                   │
│                                                           │
│  Check status:                                            │
│  $ docker compose ps                                      │
└───────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────┐
│  LOGS & MONITORING                                        │
├───────────────────────────────────────────────────────────┤
│  Follow all logs:                                         │
│  $ docker compose logs -f                                 │
│                                                           │
│  Follow n8n logs only:                                    │
│  $ docker compose logs -f n8n                             │
│                                                           │
│  Show last 100 lines:                                     │
│  $ docker compose logs --tail=100 n8n                     │
│                                                           │
│  Monitor resources:                                       │
│  $ docker stats                                           │
└───────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────┐
│  RESTART & STOP                                           │
├───────────────────────────────────────────────────────────┤
│  Restart n8n only:                                        │
│  $ docker compose restart n8n                             │
│                                                           │
│  Restart all:                                             │
│  $ docker compose restart                                 │
│                                                           │
│  Stop all (keep data):                                    │
│  $ docker compose down                                    │
│                                                           │
│  Stop all (remove data):                                  │
│  $ docker compose down -v                                 │
└───────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────┐
│  BACKUP & RESTORE                                         │
├───────────────────────────────────────────────────────────┤
│  Backup data:                                             │
│  $ tar czf backup-$(date +%Y%m%d).tar.gz data/           │
│                                                           │
│  Restore data:                                            │
│  $ docker compose down                                    │
│  $ tar xzf backup-20241110.tar.gz                         │
│  $ docker compose up -d                                   │
│                                                           │
│  Backup PostgreSQL only:                                  │
│  $ docker compose exec postgres pg_dump -U n8n n8n > backup.sql │
└───────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────┐
│  DATABASE ACCESS                                          │
├───────────────────────────────────────────────────────────┤
│  PostgreSQL CLI:                                          │
│  $ docker compose exec postgres psql -U n8n -d n8n       │
│                                                           │
│  Redis CLI:                                               │
│  $ docker compose exec redis redis-cli -a yourpassword   │
│                                                           │
│  Redis info:                                              │
│  $ docker compose exec redis redis-cli -a pass INFO      │
└───────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────┐
│  TROUBLESHOOTING                                          │
├───────────────────────────────────────────────────────────┤
│  Check disk space:                                        │
│  $ df -h                                                  │
│  $ du -sh data/*                                          │
│                                                           │
│  Check ports:                                             │
│  $ sudo lsof -i :5678                                     │
│  $ sudo netstat -tlnp | grep 5678                         │
│                                                           │
│  Clean Docker:                                            │
│  $ docker system prune -a                                 │
│                                                           │
│  View container details:                                  │
│  $ docker inspect n8n                                     │
└───────────────────────────────────────────────────────────┘
```

---

## 🎯 CONCLUSION

```
╔═══════════════════════════════════════════════════════════╗
║          SETUP n8n - RINGKASAN LENGKAP                    ║
╚═══════════════════════════════════════════════════════════╝

  Apa itu setup ini?
  ─────────────────────
  Setup n8n untuk local development dengan 3 komponen:
  • n8n (aplikasi automation)
  • PostgreSQL (database)
  • Redis (cache & queue)

  Data disimpan dimana?
  ────────────────────────
  📁 ./data/
     ├── postgres/  (database)
     ├── redis/     (cache)
     ├── n8n/       (workflows)
     └── files/     (uploads)

  Cara akses?
  ───────────────
  🌐 Browser:      http://localhost:5678
  🔧 PostgreSQL:   localhost:5432
  🔧 Redis:        localhost:6379

  Keamanan?
  ─────────────
  ✅ Login n8n dengan username/password
  ✅ PostgreSQL protected dengan password
  ✅ Redis protected dengan password
  ✅ Credentials di-encrypt dengan N8N_ENCRYPTION_KEY

  Command penting?
  ────────────────────
  Start:   docker compose up -d
  Stop:    docker compose down
  Logs:    docker compose logs -f
  Backup:  tar czf backup.tar.gz data/

  Butuh bantuan?
  ──────────────────
  📄 README.md           (Setup guide)
  📄 ARCHITECTURE.md     (Technical docs)
  📄 DIAGRAMS.md         (Visual guide)
  📄 VISUAL-GUIDE.md     (This file!)

╚═══════════════════════════════════════════════════════════╝
```

---

**File**: VISUAL-GUIDE.md  
**Created**: 2025-11-10  
**Purpose**: ASCII diagram guide untuk n8n setup  
**Best viewed**: Monospace font, terminal atau text editor

Semua diagram di file ini langsung bisa dibaca tanpa perlu tool tambahan! 🎉
