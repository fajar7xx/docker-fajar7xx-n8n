# n8n Docker Setup - Local Development

Setup n8n untuk local development menggunakan Docker Compose dengan PostgreSQL, Redis, dan resource management.

## Arsitektur

Setup ini menggunakan arsitektur 3-tier dengan n8n sebagai aplikasi utama, PostgreSQL untuk database, dan Redis untuk queue/cache.

```
n8n (Port 5678) ──┬──> PostgreSQL (Port 5432)
                  └──> Redis (Port 6379)
                        ↓
                   ./data/ (Bind Mounts)
```

**📐 Untuk dokumentasi arsitektur lengkap dengan diagram Mermaid, lihat [ARCHITECTURE.md](./ARCHITECTURE.md)**

Arsitektur ini mencakup:
- System architecture diagram
- Data flow sequences
- Resource management
- Network topology
- Deployment lifecycle
- Backup/restore strategies
- Development vs Production comparison

## File yang Tersedia

- `compose.yaml` - **Local development** (PostgreSQL + Redis + Debug mode)
- `compose.production.yaml` - Production dengan queue mode & workers
- `.env.example` - Template environment variables
- `.gitignore` - Exclude data sensitif

## Quick Start

### 1. Setup Environment

```bash
# Copy template environment
cp .env.example .env

# Generate encryption key
openssl rand -hex 16

# Generate passwords
openssl rand -base64 16  # Untuk PostgreSQL
openssl rand -base64 16  # Untuk Redis
```

### 2. Edit .env

```bash
nano .env
```

Ganti nilai berikut:
- `N8N_ENCRYPTION_KEY` - Hasil generate di atas
- `POSTGRES_PASSWORD` - Password PostgreSQL
- `REDIS_PASSWORD` - Password Redis

### 3. Jalankan Services

```bash
# Start semua services
docker compose up -d

# Monitor logs real-time
docker compose logs -f

# Cek status services
docker compose ps
```

### 4. Akses n8n

Buka browser: **http://localhost:5678**

### 5. Stop Services

```bash
# Stop services
docker compose down

# Stop dan hapus volumes (HAPUS SEMUA DATA!)
docker compose down -v
```

## Services yang Berjalan

### n8n (Main Application)
- **Port**: 5678
- **Mode**: Development
- **Resource Limits**: 4 CPU cores, 4GB RAM
- **Features**:
  - Debug logging (`N8N_LOG_LEVEL=debug`)
  - Diagnostics enabled
  - Extended timeouts (10 min - 2 jam)
  - Full function node access (npm packages allowed)
  - Save all executions untuk debugging

### PostgreSQL (Database)
- **Port**: 5432 (exposed untuk tools seperti pgAdmin/DBeaver)
- **Image**: postgres:latest
- **Data Location**: `./data/postgres/`
- **Healthcheck**: Otomatis cek database ready

### Redis (Queue & Cache)
- **Port**: 6379 (exposed untuk tools seperti RedisInsight)
- **Image**: redis:latest
- **Data Location**: `./data/redis/`
- **Authentication**: Password protected
- **Persistence**: AOF (append-only file)

## Resource Limits

| Service | CPU Limit | CPU Min | Memory Limit | Memory Min |
|---------|-----------|---------|--------------|------------|
| n8n | 4 cores | 0.25 core | 4GB | 256MB |
| PostgreSQL | - | - | - | - |
| Redis | - | - | - | - |

## Data Management

### Struktur Folder

```
/home/fajarsiagian/docker-apps/n8n/
├── compose.yaml
├── compose.production.yaml
├── .env
├── .env.example
├── .gitignore
└── data/                    # ← Data persistent (di .gitignore)
    ├── postgres/            # Database PostgreSQL
    ├── redis/               # Redis data
    ├── n8n/                 # Workflows, credentials, settings
    └── files/               # File uploads/downloads
```

### Backup Data

```bash
# Backup semua data (simple copy)
tar czf n8n-backup-$(date +%Y%m%d).tar.gz data/

# Atau backup per service
tar czf n8n-data-backup.tar.gz data/n8n/
tar czf postgres-backup.tar.gz data/postgres/
tar czf redis-backup.tar.gz data/redis/

# Backup PostgreSQL database (SQL dump)
docker compose exec postgres pg_dump -U n8n n8n > n8n-backup.sql
```

### Restore Data

```bash
# Restore dari backup folder
tar xzf n8n-backup-20241110.tar.gz

# Restore PostgreSQL dari SQL dump
cat n8n-backup.sql | docker compose exec -T postgres psql -U n8n n8n

# Restart services
docker compose restart
```

### Reset Semua Data

```bash
# PERINGATAN: Ini akan menghapus semua workflows, credentials, dan data!

# Stop services
docker compose down

# Hapus folder data
rm -rf data/

# Buat ulang folder
mkdir -p data/{postgres,redis,n8n,files}

# Start ulang
docker compose up -d
```

## Development Features

### Debug & Logging

```bash
# Lihat logs dengan timestamp
docker compose logs -f --timestamps

# Lihat logs specific service
docker compose logs -f n8n
docker compose logs -f postgres
docker compose logs -f redis

# Filter logs by level
docker compose logs n8n | grep ERROR
docker compose logs n8n | grep DEBUG
```

### Database Access (PostgreSQL)

```bash
# Akses PostgreSQL CLI
docker compose exec postgres psql -U n8n -d n8n

# Atau gunakan GUI tools:
# - pgAdmin: http://localhost (connect to localhost:5432)
# - DBeaver: Connect to localhost:5432
# - TablePlus: Connect to localhost:5432
```

**Connection Info:**
- Host: `localhost`
- Port: `5432`
- Database: `n8n`
- User: `n8n`
- Password: (sesuai di .env)

### Redis Access

```bash
# Akses Redis CLI
docker compose exec redis redis-cli -a your_redis_password

# Test connection
docker compose exec redis redis-cli -a your_redis_password ping

# Atau gunakan GUI tools:
# - RedisInsight: Connect to localhost:6379
# - Another Redis Desktop Manager
```

### Resource Monitoring

```bash
# Monitor penggunaan resource real-time
docker stats

# Atau specific containers
docker stats n8n n8n-postgres n8n-redis

# Lihat disk usage
du -sh data/*
```

## Configuration

### Environment Variables Lengkap

| Variable | Deskripsi | Default | Catatan |
|----------|-----------|---------|---------|
| **n8n Core** |
| `N8N_PORT` | Port n8n | 5678 | Internal port |
| `N8N_PROTOCOL` | http/https | http | Local = http |
| `N8N_HOST` | Hostname | localhost | Local development |
| `WEBHOOK_URL` | Webhook URL | http://localhost:5678/ | |
| `N8N_ENCRYPTION_KEY` | Encryption key | - | **WAJIB GANTI** |
| `NODE_ENV` | Environment | development | Local = development |
| **Logging & Debug** |
| `N8N_LOG_LEVEL` | Log level | debug | development mode |
| `N8N_LOG_OUTPUT` | Output type | console | Real-time logs |
| `N8N_DIAGNOSTICS_ENABLED` | Diagnostics | true | Troubleshooting |
| **Database** |
| `POSTGRES_USER` | DB user | n8n | |
| `POSTGRES_PASSWORD` | DB password | - | **WAJIB GANTI** |
| `POSTGRES_DB` | DB name | n8n | |
| **Redis** |
| `REDIS_PASSWORD` | Redis password | - | **WAJIB GANTI** |
| **Security** |
| `N8N_SECURE_COOKIE` | Secure cookie | false | Local = false |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | File permissions | false | Dev = false |
| **Executions** |
| `EXECUTIONS_TIMEOUT` | Default timeout | 600 | 10 menit |
| `EXECUTIONS_TIMEOUT_MAX` | Max timeout | 7200 | 2 jam |
| `EXECUTIONS_DATA_SAVE_ON_ERROR` | Save errors | all | Debugging |
| `EXECUTIONS_DATA_SAVE_ON_SUCCESS` | Save success | all | Debugging |
| **Function Nodes** |
| `NODE_FUNCTION_ALLOW_EXTERNAL` | Allow npm packages | * | Full access |
| `NODE_FUNCTION_ALLOW_BUILTIN` | Allow built-in modules | * | Full access |
| **Timezone** |
| `TZ` | Timezone | Asia/Jakarta | |
| `GENERIC_TIMEZONE` | n8n timezone | Asia/Jakarta | |

### Ubah Resource Limits

Edit `compose.yaml`:

```yaml
n8n:
  deploy:
    resources:
      limits:
        cpus: "4.0"    # Ubah sesuai kebutuhan
        memory: 4G     # Ubah sesuai kebutuhan
      reservations:
        cpus: "0.25"
        memory: 256M
```

## Troubleshooting

### Service tidak start

```bash
# Cek status
docker compose ps

# Cek logs
docker compose logs

# Cek healthcheck
docker compose ps --format "table {{.Name}}\t{{.Status}}\t{{.Health}}"
```

### PostgreSQL connection error

```bash
# Test PostgreSQL
docker compose exec postgres pg_isready -U n8n -d n8n

# Restart PostgreSQL
docker compose restart postgres

# Wait for healthy status
docker compose ps postgres
```

### Redis connection error

```bash
# Test Redis dengan password
docker compose exec redis redis-cli -a your_redis_password ping

# Cek Redis logs
docker compose logs redis

# Restart Redis
docker compose restart redis
```

### n8n tidak bisa akses database/redis

```bash
# Pastikan dependencies healthy
docker compose ps

# Restart n8n (akan wait dependencies)
docker compose restart n8n

# Atau restart semua
docker compose restart
```

### Port sudah digunakan

```bash
# Cek port yang digunakan
sudo netstat -tlnp | grep -E '5678|5432|6379'

# Atau gunakan lsof
sudo lsof -i :5678
sudo lsof -i :5432
sudo lsof -i :6379

# Stop service yang konflik atau ubah port di .env
```

### Disk space penuh

```bash
# Cek ukuran data
du -sh data/*

# Cleanup old executions via n8n UI:
# Settings → Executions → Clear

# Cleanup Redis
docker compose exec redis redis-cli -a your_redis_password FLUSHDB

# Atau backup & reset data (lihat section Data Management)
```

### Memory issues

```bash
# Cek memory usage
docker stats --no-stream

# Turunkan resource limits di compose.yaml
# Restart services
docker compose down && docker compose up -d
```

## Production Deployment

Untuk production, gunakan `compose.production.yaml` yang memiliki:
- Queue mode dengan workers
- Auto-restart policy
- Stricter security settings
- Named volumes
- No exposed ports (security)

```bash
docker compose -f compose.production.yaml up -d
```

## Tools & Extensions

### Recommended Tools

**Database Management:**
- [pgAdmin](https://www.pgadmin.org/) - PostgreSQL GUI
- [DBeaver](https://dbeaver.io/) - Universal database tool
- [TablePlus](https://tableplus.com/) - Modern database client

**Redis Management:**
- [RedisInsight](https://redis.com/redis-enterprise/redis-insight/) - Official Redis GUI
- [Another Redis Desktop Manager](https://github.com/qishibo/AnotherRedisDesktopManager)

**Monitoring:**
- [Portainer](https://www.portainer.io/) - Docker container management
- [Lazydocker](https://github.com/jesseduffield/lazydocker) - Terminal UI for docker

### n8n Community Nodes

Install custom nodes via n8n UI:
Settings → Community Nodes → Install

Popular nodes:
- n8n-nodes-text-manipulation
- n8n-nodes-puppeteer
- n8n-nodes-google-sheets-advanced

## Dokumentasi & Resources

### Official Documentation
- [n8n Documentation](https://docs.n8n.io/)
- [n8n GitHub](https://github.com/n8n-io/n8n)
- [n8n Community Forum](https://community.n8n.io/)
- [n8n Templates](https://n8n.io/workflows/)

### Docker Documentation
- [Docker Compose Reference](https://docs.docker.com/compose/compose-file/)
- [Docker Resource Limits](https://docs.docker.com/config/containers/resource_constraints/)

### Database Documentation
- [PostgreSQL Docs](https://www.postgresql.org/docs/)
- [Redis Docs](https://redis.io/docs/)

## Security Notes

**Untuk Local Development (Current Setup):**
- ✅ Redis dengan password
- ✅ PostgreSQL dengan password
- ✅ n8n dengan encryption key
- ✅ HTTP OK untuk localhost
- ✅ Ports exposed untuk debugging

**Untuk Production Deployment:**
- 🔒 Gunakan HTTPS dengan reverse proxy
- 🔒 Jangan expose PostgreSQL & Redis ports
- 🔒 Enable secure cookies
- 🔒 Gunakan strong passwords (32+ chars)
- 🔒 Setup firewall rules
- 🔒 Regular backups
- 🔒 Update images regularly

## License & Credits

- **n8n**: Fair-code licensed (Apache 2.0 with Commons Clause)
- **PostgreSQL**: PostgreSQL License
- **Redis**: BSD License

Setup ini dibuat untuk local development environment dengan fokus pada developer experience dan debugging capabilities.
