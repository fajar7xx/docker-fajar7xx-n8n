# n8n Architecture Diagrams - Visual Guide

Panduan visual arsitektur n8n dengan diagram yang mudah dipahami.

> **💡 Tip**: Buka file ini di GitHub untuk melihat diagram ter-render secara otomatis!

---

## 🏗️ 1. Arsitektur Sistem (Simpel)

Ini adalah arsitektur dasar setup kita:

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#1e88e5','primaryTextColor':'#fff','primaryBorderColor':'#0d47a1','lineColor':'#424242','secondaryColor':'#336791','tertiaryColor':'#dc382d'}}}%%
graph TD
    A[👤 Developer<br/>Browser] -->|Port 5678| B[🚀 n8n Application]
    B -->|Query| C[(🐘 PostgreSQL<br/>Database)]
    B -->|Cache| D[(📦 Redis<br/>Queue)]
    
    C -.->|Data| E[💾 ./data/postgres/]
    D -.->|Data| F[💾 ./data/redis/]
    B -.->|Config| G[💾 ./data/n8n/]
    
    style A fill:#4caf50,stroke:#2e7d32,stroke-width:3px,color:#fff
    style B fill:#1e88e5,stroke:#0d47a1,stroke-width:3px,color:#fff
    style C fill:#336791,stroke:#1a3a52,stroke-width:3px,color:#fff
    style D fill:#dc382d,stroke:#a41e11,stroke-width:3px,color:#fff
    style E fill:#ffa726,stroke:#f57c00,stroke-width:2px,color:#000
    style F fill:#ffa726,stroke:#f57c00,stroke-width:2px,color:#000
    style G fill:#ffa726,stroke:#f57c00,stroke-width:2px,color:#000
```

**Penjelasan:**
- 👤 **Developer** mengakses n8n via browser di port 5678
- 🚀 **n8n** adalah aplikasi utama yang mengatur workflows
- 🐘 **PostgreSQL** menyimpan workflows, credentials, dan executions
- 📦 **Redis** menangani queue dan caching
- 💾 **Data folders** menyimpan semua data secara persistent

---

## 🔄 2. Alur Kerja (Flow)

Bagaimana workflow berjalan dari awal sampai selesai:

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'14px'}}}%%
graph LR
    A[1️⃣ Create<br/>Workflow] --> B[2️⃣ Save to<br/>PostgreSQL]
    B --> C[3️⃣ Execute<br/>Workflow]
    C --> D[4️⃣ Queue in<br/>Redis]
    D --> E[5️⃣ Process<br/>Nodes]
    E --> F[6️⃣ Save<br/>Results]
    F --> G[✅ Done]
    
    style A fill:#42a5f5,stroke:#1976d2,stroke-width:2px,color:#fff
    style B fill:#336791,stroke:#1a3a52,stroke-width:2px,color:#fff
    style C fill:#42a5f5,stroke:#1976d2,stroke-width:2px,color:#fff
    style D fill:#dc382d,stroke:#a41e11,stroke-width:2px,color:#fff
    style E fill:#42a5f5,stroke:#1976d2,stroke-width:2px,color:#fff
    style F fill:#336791,stroke:#1a3a52,stroke-width:2px,color:#fff
    style G fill:#4caf50,stroke:#2e7d32,stroke-width:3px,color:#fff
```

**Step-by-step:**
1. Developer membuat workflow di UI
2. Workflow disimpan ke PostgreSQL
3. Developer execute workflow
4. Execution di-queue di Redis
5. n8n memproses setiap node
6. Hasil disimpan ke database
7. Selesai!

---

## 🌐 3. Network & Ports

Port apa saja yang terbuka dan siapa yang bisa akses:

```mermaid
%%{init: {'theme':'base'}}%%
graph TB
    subgraph HOST["💻 Host Machine (localhost)"]
        U1[🌐 Browser]
        U2[🔧 pgAdmin]
        U3[🔧 RedisInsight]
    end
    
    subgraph DOCKER["🐳 Docker Network"]
        N[n8n<br/>:5678]
        P[(PostgreSQL<br/>:5432)]
        R[(Redis<br/>:6379)]
    end
    
    U1 -.->|localhost:5678| N
    U2 -.->|localhost:5432| P
    U3 -.->|localhost:6379| R
    
    N -->|internal| P
    N -->|internal| R
    
    style HOST fill:#e8f5e9,stroke:#4caf50,stroke-width:2px
    style DOCKER fill:#e3f2fd,stroke:#1e88e5,stroke-width:2px
    style N fill:#1e88e5,stroke:#0d47a1,stroke-width:2px,color:#fff
    style P fill:#336791,stroke:#1a3a52,stroke-width:2px,color:#fff
    style R fill:#dc382d,stroke:#a41e11,stroke-width:2px,color:#fff
```

**Port Mapping:**
- **5678** → n8n UI (untuk browser)
- **5432** → PostgreSQL (untuk pgAdmin/DBeaver)
- **6379** → Redis (untuk RedisInsight)

---

## 🚀 4. Startup Sequence (Urutan Nyala)

Bagaimana services start dengan benar:

```mermaid
%%{init: {'theme':'base'}}%%
graph TD
    START([🎬 docker compose up]) --> PG[⏳ Start PostgreSQL]
    START --> RD[⏳ Start Redis]
    
    PG --> PG_CHECK{✅ PostgreSQL<br/>Healthy?}
    RD --> RD_CHECK{✅ Redis<br/>Healthy?}
    
    PG_CHECK -->|Yes| WAIT[⏸️ Wait Both Ready]
    PG_CHECK -->|No ⏱️| PG
    
    RD_CHECK -->|Yes| WAIT
    RD_CHECK -->|No ⏱️| RD
    
    WAIT --> N8N[🚀 Start n8n]
    N8N --> N8N_CHECK{✅ n8n<br/>Healthy?}
    N8N_CHECK -->|Yes| READY[✨ All Ready!]
    N8N_CHECK -->|No ⏱️| N8N
    
    READY --> RUN[🟢 System Running]
    
    style START fill:#4caf50,stroke:#2e7d32,stroke-width:3px,color:#fff
    style READY fill:#4caf50,stroke:#2e7d32,stroke-width:3px,color:#fff
    style RUN fill:#4caf50,stroke:#2e7d32,stroke-width:3px,color:#fff
    style PG fill:#336791,stroke:#1a3a52,stroke-width:2px,color:#fff
    style RD fill:#dc382d,stroke:#a41e11,stroke-width:2px,color:#fff
    style N8N fill:#1e88e5,stroke:#0d47a1,stroke-width:2px,color:#fff
```

**Penjelasan:**
1. PostgreSQL dan Redis start bersamaan
2. System tunggu sampai keduanya healthy
3. Baru n8n start (butuh database ready)
4. Setelah n8n healthy, sistem siap digunakan!

---

## 📁 5. Struktur Data (Folder)

Dimana data disimpan di komputer Anda:

```mermaid
%%{init: {'theme':'base'}}%%
graph TD
    ROOT[📁 ./data/]
    
    ROOT --> PG[📂 postgres/<br/><small>Database files</small>]
    ROOT --> RD[📂 redis/<br/><small>Cache & queue</small>]
    ROOT --> N8N[📂 n8n/<br/><small>Workflows & settings</small>]
    ROOT --> FILES[📂 files/<br/><small>Uploads & downloads</small>]
    
    PG --> PG1[📄 Database tables]
    RD --> RD1[📄 appendonly.aof]
    N8N --> N8N1[📄 .config/]
    FILES --> F1[📄 uploads/]
    
    style ROOT fill:#ffa726,stroke:#f57c00,stroke-width:3px,color:#000
    style PG fill:#336791,stroke:#1a3a52,stroke-width:2px,color:#fff
    style RD fill:#dc382d,stroke:#a41e11,stroke-width:2px,color:#fff
    style N8N fill:#1e88e5,stroke:#0d47a1,stroke-width:2px,color:#fff
    style FILES fill:#66bb6a,stroke:#43a047,stroke-width:2px,color:#fff
```

**Lokasi Data:**
- `./data/postgres/` → Semua data database
- `./data/redis/` → Cache dan queue data
- `./data/n8n/` → Workflows, credentials, settings
- `./data/files/` → File yang di-upload/download workflows

---

## 💾 6. Backup & Restore (Simpel)

Cara backup dan restore data:

```mermaid
%%{init: {'theme':'base'}}%%
graph LR
    subgraph BACKUP["💾 Backup"]
        B1[📁 ./data/] -->|tar czf| B2[📦 backup.tar.gz]
    end
    
    subgraph RESTORE["♻️ Restore"]
        R1[📦 backup.tar.gz] -->|tar xzf| R2[📁 ./data/]
    end
    
    B2 -.->|Copy to safe place| CLOUD[(☁️ Cloud Storage)]
    CLOUD -.->|Download when needed| R1
    
    style B1 fill:#ffa726,stroke:#f57c00,stroke-width:2px,color:#000
    style B2 fill:#66bb6a,stroke:#43a047,stroke-width:2px,color:#fff
    style R1 fill:#66bb6a,stroke:#43a047,stroke-width:2px,color:#fff
    style R2 fill:#ffa726,stroke:#f57c00,stroke-width:2px,color:#000
    style CLOUD fill:#42a5f5,stroke:#1976d2,stroke-width:2px,color:#fff
```

**Backup Command:**
```bash
tar czf n8n-backup-$(date +%Y%m%d).tar.gz data/
```

**Restore Command:**
```bash
tar xzf n8n-backup-20241110.tar.gz
docker compose restart
```

---

## 🔒 7. Security Model (Keamanan)

Layer keamanan yang ada:

```mermaid
%%{init: {'theme':'base'}}%%
graph TD
    A[👤 User] --> B{🔐 Login?}
    B -->|❌ No| DENY[🚫 Access Denied]
    B -->|✅ Yes| C[🔓 n8n Access]
    
    C --> D{Action?}
    D -->|Save Workflow| E[(🔒 PostgreSQL<br/>with Password)]
    D -->|Queue Task| F[(🔒 Redis<br/>with Password)]
    D -->|Access Files| G[📁 Protected Files]
    
    E -.->|Encrypted| H[💾 Encrypted Storage]
    F -.->|Encrypted| H
    
    style A fill:#4caf50,stroke:#2e7d32,stroke-width:2px,color:#fff
    style B fill:#ff9800,stroke:#e65100,stroke-width:2px,color:#fff
    style DENY fill:#f44336,stroke:#c62828,stroke-width:3px,color:#fff
    style C fill:#4caf50,stroke:#2e7d32,stroke-width:2px,color:#fff
    style E fill:#336791,stroke:#1a3a52,stroke-width:2px,color:#fff
    style F fill:#dc382d,stroke:#a41e11,stroke-width:2px,color:#fff
    style H fill:#9c27b0,stroke:#6a1b9a,stroke-width:2px,color:#fff
```

**Security Layers:**
1. ✅ n8n login authentication
2. ✅ PostgreSQL password protection
3. ✅ Redis password protection
4. ✅ Encryption key untuk credentials
5. ✅ File permission controls

---

## 📊 8. Resource Usage (Penggunaan Resource)

Berapa resource yang digunakan setiap service:

```mermaid
%%{init: {'theme':'base'}}%%
pie title CPU Allocation
    "n8n (Max 4 cores)" : 4
    "PostgreSQL" : 2
    "Redis" : 1
    "System" : 1
```

```mermaid
%%{init: {'theme':'base'}}%%
pie title Memory Allocation
    "n8n (4GB)" : 4096
    "PostgreSQL (1GB)" : 1024
    "Redis (512MB)" : 512
    "System" : 2048
```

**Resource Limits:**
- **n8n**: 4 CPU cores, 4GB RAM (max)
- **PostgreSQL**: Shared CPU, ~1GB RAM
- **Redis**: Shared CPU, ~512MB RAM

---

## 🔄 9. Workflow Execution (Detail)

Apa yang terjadi saat workflow dijalankan:

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'fontSize':'13px'}}}%%
sequenceDiagram
    actor Dev as 👤 Developer
    participant UI as 🌐 Browser
    participant N8N as 🚀 n8n
    participant PG as 🐘 PostgreSQL
    participant RD as 📦 Redis
    
    Dev->>UI: Click Execute
    UI->>N8N: POST /execute
    N8N->>PG: Get Workflow
    PG-->>N8N: Workflow Data
    N8N->>RD: Queue Execution
    RD-->>N8N: Queued ✅
    
    N8N->>N8N: Process Nodes
    loop Every Node
        N8N->>N8N: Execute Node
        N8N->>PG: Save Progress
    end
    
    N8N->>PG: Save Results
    N8N->>RD: Clear Queue
    N8N-->>UI: Execution Complete ✅
    UI-->>Dev: Show Results
```

**Timeline:**
1. Developer klik execute
2. n8n ambil workflow dari database
3. Execution masuk queue
4. n8n proses setiap node satu per satu
5. Progress disimpan ke database
6. Hasil final dikembalikan ke user

---

## ⚡ 10. Performance Tips

Cara optimasi performa:

```mermaid
%%{init: {'theme':'base'}}%%
graph TD
    A[🔍 Query] --> B{📦 In Redis?}
    B -->|✅ Yes| C[⚡ Fast Return<br/>< 5ms]
    B -->|❌ No| D[🐘 Query PostgreSQL]
    D --> E[💾 Store in Redis]
    E --> F[📤 Return Result]
    
    C --> G[😊 Happy User]
    F --> G
    
    style A fill:#42a5f5,stroke:#1976d2,stroke-width:2px,color:#fff
    style B fill:#ff9800,stroke:#e65100,stroke-width:2px,color:#fff
    style C fill:#4caf50,stroke:#2e7d32,stroke-width:3px,color:#fff
    style D fill:#336791,stroke:#1a3a52,stroke-width:2px,color:#fff
    style E fill:#dc382d,stroke:#a41e11,stroke-width:2px,color:#fff
    style G fill:#4caf50,stroke:#2e7d32,stroke-width:3px,color:#fff
```

**Optimization Strategy:**
- Redis cache untuk query yang sering
- PostgreSQL untuk data persistent
- Hasil di-cache untuk performa maksimal

---

## 🆚 11. Development vs Production

Perbedaan setup local vs production:

```mermaid
%%{init: {'theme':'base'}}%%
graph TB
    subgraph DEV["💻 Development (Current)"]
        D1[n8n<br/>Single Instance]
        D2[Debug Logging]
        D3[Exposed Ports]
        D4[Bind Mounts]
        
        D1 --> D2
        D1 --> D3
        D1 --> D4
    end
    
    subgraph PROD["🚀 Production (Upgrade)"]
        P1[n8n Main]
        P2[n8n Worker 1]
        P3[n8n Worker 2]
        P4[No Exposed Ports]
        P5[SSL/HTTPS]
        P6[Auto Backup]
        
        P1 --> P4
        P2 --> P4
        P3 --> P4
        P1 --> P5
        P1 --> P6
    end
    
    style DEV fill:#e3f2fd,stroke:#1e88e5,stroke-width:2px
    style PROD fill:#e8f5e9,stroke:#4caf50,stroke-width:2px
    style D1 fill:#42a5f5,stroke:#1976d2,stroke-width:2px,color:#fff
    style P1 fill:#4caf50,stroke:#2e7d32,stroke-width:2px,color:#fff
    style P2 fill:#66bb6a,stroke:#43a047,stroke-width:2px,color:#fff
    style P3 fill:#66bb6a,stroke:#43a047,stroke-width:2px,color:#fff
```

**Development Features:**
- ✅ Debug mode
- ✅ Port exposed untuk tools
- ✅ Manual restart
- ✅ Easy data access

**Production Features:**
- ✅ Multiple workers
- ✅ Auto restart
- ✅ SSL/HTTPS
- ✅ Internal network only

---

## 🎯 12. Complete System Overview

Gambaran lengkap semua komponen:

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'fontSize':'12px'}}}%%
graph TB
    subgraph USER["👥 Users & Tools"]
        U1[👤 Developer]
        U2[🔧 pgAdmin]
        U3[🔧 RedisInsight]
    end
    
    subgraph DOCKER["🐳 Docker Containers"]
        N8N[🚀 n8n<br/>:5678<br/>4 cores, 4GB]
        PG[(🐘 PostgreSQL<br/>:5432<br/>Database)]
        RD[(📦 Redis<br/>:6379<br/>Cache)]
    end
    
    subgraph DATA["💾 Data Storage"]
        D1[📁 postgres/]
        D2[📁 redis/]
        D3[📁 n8n/]
        D4[📁 files/]
    end
    
    U1 -->|5678| N8N
    U2 -->|5432| PG
    U3 -->|6379| RD
    
    N8N -->|queries| PG
    N8N -->|cache| RD
    
    PG -.->|persist| D1
    RD -.->|persist| D2
    N8N -.->|config| D3
    N8N -.->|uploads| D4
    
    style USER fill:#e8f5e9,stroke:#4caf50,stroke-width:2px
    style DOCKER fill:#e3f2fd,stroke:#1e88e5,stroke-width:2px
    style DATA fill:#fff3e0,stroke:#ffa726,stroke-width:2px
    style N8N fill:#1e88e5,stroke:#0d47a1,stroke-width:3px,color:#fff
    style PG fill:#336791,stroke:#1a3a52,stroke-width:2px,color:#fff
    style RD fill:#dc382d,stroke:#a41e11,stroke-width:2px,color:#fff
```

---

## 📝 Legend (Penjelasan Simbol)

| Symbol | Meaning |
|--------|---------|
| 👤 | User / Developer |
| 🌐 | Browser / Web UI |
| 🚀 | n8n Application |
| 🐘 | PostgreSQL Database |
| 📦 | Redis Cache |
| 💾 | Data Storage |
| 📁 | Folder / Directory |
| 🔒 | Security / Encrypted |
| ✅ | Success / Healthy |
| ❌ | Failed / Error |
| ⏳ | Loading / Waiting |
| 🔧 | Tools / Utilities |
| ⚡ | Fast / Optimized |
| 🔄 | Process / Loop |

---

## 🎨 Cara Melihat Diagram

### Di GitHub/GitLab:
1. Upload file ini ke repository
2. Buka di web browser
3. Diagram otomatis ter-render!

### Di VS Code:
1. Install extension: "Markdown Preview Mermaid Support"
2. Klik kanan → "Open Preview"
3. Lihat diagram secara real-time

### Di Obsidian:
1. Buka file ini
2. Switch ke Preview mode
3. Diagram langsung muncul!

### Online:
1. Buka https://mermaid.live
2. Copy-paste diagram code
3. Edit dan export

---

## 💡 Tips Membaca Diagram

1. **Warna**:
   - 🔵 Biru = n8n components
   - 🔵 Dark Blue = PostgreSQL
   - 🔴 Red = Redis
   - 🟢 Green = Success/User
   - 🟠 Orange = Data/Storage

2. **Garis**:
   - `→` Solid = Direct connection
   - `-.->` Dashed = Indirect/Async

3. **Shape**:
   - `[ ]` Rectangle = Process
   - `( )` Circle = Start/End
   - `{ }` Diamond = Decision
   - `[( )]` Cylinder = Database

---

**Last Updated**: 2025-11-10  
**File**: DIAGRAMS.md  
**Purpose**: Visual guide untuk arsitektur n8n local development

Semua diagram ini render otomatis di GitHub! 🎉
