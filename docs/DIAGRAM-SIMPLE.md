# Diagram n8n - SUPER SIMPLE 

Diagram yang sangat mudah dipahami untuk pemula.

> 💡 **Buka file ini di GitHub untuk melihat diagram yang cantik!**

---

## 1. Apa itu n8n? (Konsep Dasar)

```mermaid
graph LR
    A[💻 Kamu] --> B[🌐 Buka Browser]
    B --> C[n8n]
    C --> D[✨ Buat Automation]
    D --> E[🎉 Kerja Otomatis!]
    
    style A fill:#90EE90
    style C fill:#87CEEB
    style E fill:#FFD700
```

**Penjelasan:**
- Kamu buka browser
- Akses n8n
- Buat workflow automation
- Pekerjaan jalan otomatis!

---

## 2. Apa yang Ada di Setup Ini?

```mermaid
graph TD
    A[📦 Setup n8n Kita]
    A --> B[🚀 n8n<br/>Aplikasi Utama]
    A --> C[🗄️ PostgreSQL<br/>Simpan Data]
    A --> D[⚡ Redis<br/>Bikin Cepat]
    
    style A fill:#FFB6C1
    style B fill:#87CEEB
    style C fill:#98FB98
    style D fill:#FFE4B5
```

**Ada 3 Aplikasi:**
1. **n8n** = Aplikasi untuk buat automation
2. **PostgreSQL** = Database untuk simpan workflows
3. **Redis** = Bikin aplikasi lebih cepat

---

## 3. Gimana Cara Kerjanya?

```mermaid
graph TB
    You[👤 Kamu]
    Browser[🌐 Browser<br/>localhost:5678]
    N8N[🚀 n8n]
    DB[(🗄️ PostgreSQL<br/>Simpan Workflow)]
    Cache[(⚡ Redis<br/>Simpan Sementara)]
    
    You --> Browser
    Browser --> N8N
    N8N --> DB
    N8N --> Cache
    
    style You fill:#90EE90,stroke:#333,stroke-width:3px
    style Browser fill:#87CEEB,stroke:#333,stroke-width:3px
    style N8N fill:#FFD700,stroke:#333,stroke-width:3px
    style DB fill:#98FB98,stroke:#333,stroke-width:3px
    style Cache fill:#FFE4B5,stroke:#333,stroke-width:3px
```

**Urutan:**
1. Kamu buka browser → `localhost:5678`
2. Browser hubungi n8n
3. n8n simpan data ke PostgreSQL
4. n8n pakai Redis biar cepat

---

## 4. Dimana Data Disimpan?

```mermaid
graph TD
    Computer[💻 Komputer Kamu]
    Folder[📁 Folder 'data']
    
    Computer --> Folder
    
    Folder --> F1[📂 postgres<br/>Data database]
    Folder --> F2[📂 redis<br/>Data cache]
    Folder --> F3[📂 n8n<br/>Workflows kamu]
    Folder --> F4[📂 files<br/>File upload]
    
    style Computer fill:#FFB6C1,stroke:#333,stroke-width:3px
    style Folder fill:#FFD700,stroke:#333,stroke-width:3px
    style F1 fill:#98FB98
    style F2 fill:#FFE4B5
    style F3 fill:#87CEEB
    style F4 fill:#DDA0DD
```

**Semua data di folder `data/`:**
- `postgres/` → Database
- `redis/` → Cache
- `n8n/` → Workflows kamu
- `files/` → File-file

---

## 5. Port yang Dibuka

```mermaid
graph LR
    A[💻 Komputer Kamu] 
    
    A -->|Port 5678| B[🚀 n8n<br/>untuk browser]
    A -->|Port 5432| C[🗄️ PostgreSQL<br/>untuk pgAdmin]
    A -->|Port 6379| D[⚡ Redis<br/>untuk RedisInsight]
    
    style A fill:#FFB6C1,stroke:#333,stroke-width:3px
    style B fill:#87CEEB,stroke:#333,stroke-width:3px
    style C fill:#98FB98,stroke:#333,stroke-width:3px
    style D fill:#FFE4B5,stroke:#333,stroke-width:3px
```

**Port apa aja yang dibuka:**
- **5678** → Untuk akses n8n di browser
- **5432** → Untuk lihat database pakai pgAdmin
- **6379** → Untuk lihat Redis pakai RedisInsight

---

## 6. Cara Nyalain (Start)

```mermaid
graph TD
    Start([⚡ Mulai])
    Start --> Step1[1️⃣ Nyalain PostgreSQL]
    Start --> Step2[1️⃣ Nyalain Redis]
    
    Step1 --> Check1{✅ PostgreSQL<br/>sudah siap?}
    Step2 --> Check2{✅ Redis<br/>sudah siap?}
    
    Check1 -->|Belum| Wait1[⏳ Tunggu...]
    Check2 -->|Belum| Wait2[⏳ Tunggu...]
    Wait1 --> Check1
    Wait2 --> Check2
    
    Check1 -->|Sudah| Ready
    Check2 -->|Sudah| Ready
    
    Ready[2️⃣ Kedua Siap!] --> Step3[3️⃣ Nyalain n8n]
    Step3 --> Done([✨ Selesai!<br/>Siap dipakai])
    
    style Start fill:#90EE90,stroke:#333,stroke-width:3px
    style Done fill:#FFD700,stroke:#333,stroke-width:3px
    style Ready fill:#87CEEB,stroke:#333,stroke-width:3px
```

**Urutan nyala:**
1. PostgreSQL & Redis nyala dulu
2. Tunggu sampai keduanya siap
3. Baru n8n nyala
4. Selesai! Siap dipakai

---

## 7. Bikin Workflow (Langkah-langkah)

```mermaid
graph LR
    A([🚀 Mulai]) --> B[1️⃣ Buka Browser]
    B --> C[2️⃣ Buat Workflow]
    C --> D[3️⃣ Simpan]
    D --> E[4️⃣ Jalankan]
    E --> F([✅ Selesai!])
    
    style A fill:#90EE90,stroke:#333,stroke-width:3px
    style F fill:#FFD700,stroke:#333,stroke-width:3px
    style C fill:#87CEEB
    style D fill:#98FB98
    style E fill:#FFE4B5
```

**Langkah mudah:**
1. Buka browser → `localhost:5678`
2. Buat workflow baru
3. Simpan workflow
4. Jalankan workflow
5. Selesai!

---

## 8. Backup Data (Cara Simpan)

```mermaid
graph LR
    A[📁 Folder data/] -->|Copy| B[📦 backup.tar.gz]
    B -->|Upload| C[☁️ Cloud<br/>Google Drive]
    
    style A fill:#FFD700,stroke:#333,stroke-width:3px
    style B fill:#98FB98,stroke:#333,stroke-width:3px
    style C fill:#87CEEB,stroke:#333,stroke-width:3px
```

**Cara backup:**
1. Copy folder `data/`
2. Compress jadi file `.tar.gz`
3. Upload ke cloud (Google Drive/Dropbox)

**Command:**
```bash
tar czf backup.tar.gz data/
```

---

## 9. Restore Data (Cara Kembalikan)

```mermaid
graph LR
    A[☁️ Cloud] -->|Download| B[📦 backup.tar.gz]
    B -->|Extract| C[📁 Folder data/]
    C -->|Restart| D[✅ Data Kembali!]
    
    style A fill:#87CEEB,stroke:#333,stroke-width:3px
    style B fill:#98FB98,stroke:#333,stroke-width:3px
    style C fill:#FFD700,stroke:#333,stroke-width:3px
    style D fill:#90EE90,stroke:#333,stroke-width:3px
```

**Cara restore:**
1. Download backup dari cloud
2. Extract file `.tar.gz`
3. Restart n8n
4. Data kembali!

**Command:**
```bash
tar xzf backup.tar.gz
docker compose restart
```

---

## 10. Keamanan (Security)

```mermaid
graph TD
    User[👤 Kamu] --> Login{🔐 Login<br/>n8n?}
    Login -->|❌ Salah| Block[🚫 Ditolak]
    Login -->|✅ Benar| Access[✅ Masuk]
    
    Access --> N8N[🚀 n8n]
    N8N --> DB[🗄️ PostgreSQL<br/>🔒 Pakai Password]
    N8N --> Redis[⚡ Redis<br/>🔒 Pakai Password]
    
    style User fill:#90EE90,stroke:#333,stroke-width:3px
    style Block fill:#FF6B6B,stroke:#333,stroke-width:3px
    style Access fill:#90EE90,stroke:#333,stroke-width:3px
    style DB fill:#98FB98,stroke:#333,stroke-width:2px
    style Redis fill:#FFE4B5,stroke:#333,stroke-width:2px
```

**Keamanan yang ada:**
1. Login ke n8n (username & password)
2. PostgreSQL pakai password
3. Redis pakai password
4. Data di-encrypt

---

## 11. Troubleshooting (Kalau Error)

```mermaid
graph TD
    Problem([❌ Ada Error?])
    Problem --> Check1{n8n error?}
    Problem --> Check2{PostgreSQL error?}
    Problem --> Check3{Redis error?}
    
    Check1 -->|Ya| Fix1[🔧 Restart n8n]
    Check2 -->|Ya| Fix2[🔧 Restart PostgreSQL]
    Check3 -->|Ya| Fix3[🔧 Restart Redis]
    
    Fix1 --> Test[🧪 Test lagi]
    Fix2 --> Test
    Fix3 --> Test
    
    Test --> Works{✅ Jalan?}
    Works -->|Ya| Good([😊 Solved!])
    Works -->|Tidak| Help[📖 Baca README]
    
    style Problem fill:#FF6B6B,stroke:#333,stroke-width:3px
    style Good fill:#90EE90,stroke:#333,stroke-width:3px
    style Test fill:#FFD700,stroke:#333,stroke-width:2px
```

**Kalau ada masalah:**
1. Cek service mana yang error
2. Restart service itu
3. Test lagi
4. Kalau masih error, baca README.md

**Command restart:**
```bash
docker compose restart n8n
docker compose restart postgres
docker compose restart redis
```

---

## 12. Perbandingan: Sebelum vs Sesudah n8n

### SEBELUM n8n:
```mermaid
graph LR
    A[👤 Kamu] -->|Manual| B[📧 Cek Email]
    B -->|Manual| C[📝 Copy Data]
    C -->|Manual| D[📊 Update Sheet]
    D -->|Manual| E[💤 Capek...]
    
    style E fill:#FF6B6B,stroke:#333,stroke-width:3px
```

### SESUDAH n8n:
```mermaid
graph LR
    A[🤖 n8n] -->|Otomatis| B[📧 Cek Email]
    B -->|Otomatis| C[📝 Copy Data]
    C -->|Otomatis| D[📊 Update Sheet]
    D -->|Otomatis| E[😎 Santai...]
    
    style A fill:#90EE90,stroke:#333,stroke-width:3px
    style E fill:#FFD700,stroke:#333,stroke-width:3px
```

**Manfaat:**
- ✅ Hemat waktu
- ✅ Tidak capek
- ✅ Tidak ada kesalahan
- ✅ Jalan 24/7

---

## 13. Resource Komputer yang Dipakai

```mermaid
graph TD
    Computer[💻 Komputer Kamu<br/>8 cores, 16GB RAM]
    
    Computer --> N8N[🚀 n8n<br/>Max: 4 cores, 4GB]
    Computer --> DB[🗄️ PostgreSQL<br/>~1GB RAM]
    Computer --> Redis[⚡ Redis<br/>~512MB RAM]
    Computer --> System[🖥️ Sistem<br/>Sisanya]
    
    style Computer fill:#FFB6C1,stroke:#333,stroke-width:3px
    style N8N fill:#87CEEB,stroke:#333,stroke-width:2px
    style DB fill:#98FB98,stroke:#333,stroke-width:2px
    style Redis fill:#FFE4B5,stroke:#333,stroke-width:2px
    style System fill:#D3D3D3,stroke:#333,stroke-width:2px
```

**Penggunaan resource:**
- n8n pakai max 4GB RAM
- PostgreSQL pakai ~1GB RAM
- Redis pakai ~512MB RAM
- Sisanya untuk sistem

---

## 🎨 Warna & Simbol

| Simbol | Artinya |
|--------|---------|
| 👤 | Kamu / User |
| 💻 | Komputer |
| 🌐 | Browser / Web |
| 🚀 | n8n aplikasi |
| 🗄️ | PostgreSQL database |
| ⚡ | Redis cache |
| 📁 | Folder |
| 📦 | File backup |
| ☁️ | Cloud storage |
| ✅ | Berhasil |
| ❌ | Error / Gagal |
| 🔒 | Aman / Password |
| ⏳ | Tunggu / Loading |
| 🔧 | Perbaikan |

---

## 📚 Mau Belajar Lebih?

### 1. **Pemula (Mulai disini!)**
📄 File: `DIAGRAM-SIMPLE.md` (ini!)
- Visual sederhana
- Bahasa mudah
- Untuk pemula

### 2. **Setup & Install**
📄 File: `README.md`
- Cara install
- Command-command
- Quick start

### 3. **Detail Teknis**
📄 File: `ARCHITECTURE.md`
- Diagram detail
- Penjelasan teknis
- Untuk developer

---

## 🎯 Command Paling Penting

### Start n8n:
```bash
docker compose up -d
```

### Stop n8n:
```bash
docker compose down
```

### Lihat logs:
```bash
docker compose logs -f
```

### Restart:
```bash
docker compose restart
```

### Backup:
```bash
tar czf backup.tar.gz data/
```

### Restore:
```bash
tar xzf backup.tar.gz
docker compose restart
```

---

## ✨ Kesimpulan Sederhana

```mermaid
graph TD
    A[n8n itu apa?] --> B[Aplikasi untuk<br/>automation]
    
    C[Setup ini pakai apa?] --> D[n8n + PostgreSQL<br/>+ Redis]
    
    E[Data disimpan dimana?] --> F[Folder data/<br/>di komputer kamu]
    
    G[Gimana cara pakai?] --> H[Buka localhost:5678<br/>di browser]
    
    I[Aman gak?] --> J[Aman!<br/>Pakai password]
    
    style A fill:#87CEEB,stroke:#333,stroke-width:2px
    style C fill:#87CEEB,stroke:#333,stroke-width:2px
    style E fill:#87CEEB,stroke:#333,stroke-width:2px
    style G fill:#87CEEB,stroke:#333,stroke-width:2px
    style I fill:#87CEEB,stroke:#333,stroke-width:2px
    style B fill:#90EE90,stroke:#333,stroke-width:2px
    style D fill:#90EE90,stroke:#333,stroke-width:2px
    style F fill:#90EE90,stroke:#333,stroke-width:2px
    style H fill:#90EE90,stroke:#333,stroke-width:2px
    style J fill:#90EE90,stroke:#333,stroke-width:2px
```

**Yang Penting Diingat:**
1. ✅ n8n = aplikasi automation
2. ✅ Setup pakai 3 aplikasi (n8n, PostgreSQL, Redis)
3. ✅ Data di folder `data/`
4. ✅ Akses di `localhost:5678`
5. ✅ Aman pakai password

---

## 💬 Butuh Bantuan?

1. Baca `README.md` untuk setup
2. Lihat `ARCHITECTURE.md` untuk detail teknis
3. Cek dokumentasi resmi: https://docs.n8n.io

---

**Dibuat dengan ❤️ untuk pemula**  
**File**: DIAGRAM-SIMPLE.md  
**Tanggal**: 2025-11-10

Selamat mencoba n8n! 🎉
