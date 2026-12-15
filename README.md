<p align="center">
  <a href="https://db-all.vercel.app/">
    <img src="https://ik.imagekit.io/hqdf6t67c/Project%20Images/db-all-logo.svg" width="100" height="100" alt="db-all logo" />
  </a>
</p>

<h1 align="center">db-all CLI</h1>

<p align="center">
  <strong>Minimal, zero-dependency streaming database backup, restore, and live cross-engine migration CLI utility in TypeScript.</strong>
</p>

<p align="center">
  <a href="https://db-all.vercel.app/"><img src="https://img.shields.io/badge/Website-db--all.vercel.app-6366f1?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://www.npmjs.com/package/db-all"><img src="https://img.shields.io/npm/v/db-all?color=cb3837&style=for-the-badge&logo=npm" alt="npm version" /></a>
  <img src="https://img.shields.io/badge/Node-%3E%3D18-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node version" />
  <img src="https://img.shields.io/badge/TypeScript-Ready-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Dependencies-0%20Runtime-10b981?style=for-the-badge" alt="Zero Dependencies" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-f59e0b?style=for-the-badge" alt="License" /></a>
</p>

<p align="center">
  <strong>Supported Databases:</strong><br/>
  <a href="#-database-compatibility-matrix">
    <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
    <img src="https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
    <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
    <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
    <img src="https://img.shields.io/badge/Turso%20%2F%20libSQL-4FF8D2?style=flat-square&logoColor=black" alt="Turso / libSQL" />
  </a>
</p>

<p align="center">
  <a href="https://db-all.vercel.app/">🌐 <b>Live Web Portal</b></a> •
  <a href="#-quick-start">⚡ <b>Quick Start</b></a> •
  <a href="#-whats-new-in-v105">🆕 <b>v1.0.5</b></a> •
  <a href="#-key-features">✨ <b>Features</b></a> •
  <a href="#-architecture--how-it-works">🔄 <b>Architecture</b></a> •
  <a href="#-cli-command-reference">🛠️ <b>Commands</b></a> •
  <a href="#-configuration-flags">📋 <b>Flags</b></a> •
  <a href="#-database-compatibility-matrix">📊 <b>Matrix</b></a>
</p>

---

## ⚡ Quick Start

### Option 1: Instant Run (Recommended)
```bash
npx db-all
```

### Option 2: Global Install
```bash
npm install -g db-all
db-all
```

<details>
<summary><b>👀 Preview the Interactive Terminal Wizard Experience</b></summary>

```text
◆ Database Backup & Migration CLI (Antigravity Engine)

◇  Select Database Operation:
│  ● 🚀 1. Data Migration
│  ○ 📦 2. Data Backup
│  ○ 📊 3. Export DB Schema Graphic
│  ○ 🔄 4. Restore DB
│  ○ ⚡ 5. Test Connection
│  ○ 📜 6. Activity Logs
│  ○ 🚪 Exit
│
◇  Select Database Engine:
│  ● 🐬 MySQL / MariaDB   ○ 🐘 PostgreSQL   ○ 🍃 MongoDB
│  ○ 🗄️ SQLite            ○ 🌐 Turso / libSQL
│
◇  Discovered 6 local databases. Select target:
│  ● production_db (48 tables, 1.2 GB)
│
└  🚀 Streaming database dump with native throughput...
```
</details>

---

## 🆕 What's New in v1.0.5

- 🌐 **Turso / libSQL support** — back up, restore, and migrate serverless SQLite databases in the cloud.
- 🩺 **`preflight` command** — run a dual-endpoint connectivity and permission diagnostic before a migration.
- ⏱️ **`schedule` command** — run recurring automated backups with a simple interval (`30s`, `10m`, `6h`, `24h`).
- 🗜️ **Raw dump mode** — use `--no-zip` for a single streaming `.sql` / `.archive` file, with gzip by default.
- ☁️ **Cloud upload & alerts** — upload finished backups to an S3/GCS presigned URL and post status to Slack.
- 🧩 **More control** — custom ZIP names, schema toggle, and `--on-conflict` migration policies.

---

## ✨ Key Features

<table>
  <tr>
    <td width="50%">
      <h3>⚡ 0 Runtime Dependencies</h3>
      <p>Self-contained, bundled standalone binary. Zero external Node packages downloaded or executed at runtime for maximum security, auditability, and speed.</p>
    </td>
    <td width="50%">
      <h3>🧙 Interactive Terminal Wizard</h3>
      <p>Simply run <code>db-all</code> to trigger an interactive prompt with auto-discovery of local database instances and searchable table pickers.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>📦 Modular ZIP Archives</h3>
      <p>Produces clean, structured backup archives containing <code>DB_Structure.sql</code>, individual table data dumps, and rendered Mermaid ER diagrams.</p>
    </td>
    <td width="50%">
      <h3>🔄 Live Cross-Engine Migration</h3>
      <p>Directly stream data between heterogeneous DBMSs (e.g., MySQL ➔ Postgres, SQLite ➔ Mongo) with foreign key topological ordering and preflight validation.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>📊 Visual Schema Documentation</h3>
      <p>Generates interactive Mermaid ER diagrams and comprehensive Markdown data dictionaries from your live database with a single command.</p>
    </td>
    <td width="50%">
      <h3>🚀 Native Streaming Performance</h3>
      <p>Pipes streams directly between database utilities and Node.js stdlib pipes for minimal RAM usage, even with multi-gigabyte datasets.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🌐 Cloud Databases & Automation</h3>
      <p>Works with Turso / libSQL over HTTPS using only the auth token, and supports scheduled backups, cloud uploads, and Slack notifications.</p>
    </td>
    <td width="50%">
      <h3>🛡️ Preflight & Conflict Policies</h3>
      <p>Validate both endpoints and choose migration behavior for existing tables with <code>abort</code>, <code>drop-cascade</code>, <code>truncate</code>, or <code>append</code>.</p>
    </td>
  </tr>
</table>

---

## 🔄 Architecture & How It Works

`db-all` acts as an orchestration and streaming pipeline between database engines, file formats, and documentation visualizers:

```mermaid
flowchart LR
    subgraph Sources["🔌 Supported Databases"]
        direction TB
        M[("🐬 MySQL")]
        P[("🐘 PostgreSQL")]
        G[("🍃 MongoDB")]
        S[("🪶 SQLite")]
        T[("🌐 Turso / libSQL")]
    end

    subgraph Core["⚡ db-all Streaming Engine"]
        direction TB
        E1["Interactive Wizard / CLI Args"]
        E2["Zero-Dependency Native Pipe Stream"]
        E3["FK Topological Sorter & Preflight"]
        E4["Mermaid ER Diagram Generator"]
    end

    subgraph Targets["🎯 Destination Outputs"]
        direction TB
        T1["📦 Modular ZIP Archive<br/>(Schema + Data + ERD)"]
        T2["🔄 Live Target DBMS<br/>(Cross-Engine Streaming)"]
        T3["📊 Documentation<br/>(SCHEMA.md & Dictionary)"]
    end

    Sources ==> Core ==> Targets
```

---

## 🛠️ CLI Command Reference

`db-all` can be run completely interactively or scripted headlessly across CI/CD pipelines, cron jobs, and production servers.

```bash
# 🧙 1. Interactive terminal wizard
db-all

# 📦 2. Backup database to a modular ZIP (includes DB structure, table data & SCHEMA.md)
db-all backup -d my_database

# 🔄 3. Restore database from ZIP, .sql, or .sql.gz
db-all restore -d my_database -f ./backups/my_database.zip

# 🔀 4. Live database migration between engines
db-all migrate --src "mysql://root@127.0.0.1:3306/src_db" --dest "postgres://postgres@127.0.0.1:5432/dest_db"

# 🩺 5. Validate both endpoints before migrating
db-all preflight --src "mysql://root@127.0.0.1:3306/src_db" --dest "postgres://postgres@127.0.0.1:5432/dest_db"

# 📊 6. Export schema documentation with Mermaid ER diagram
db-all schema -d my_database

# 🔌 7. Test connection and database reachability
db-all test-connection -d my_database

# 📑 8. List databases or tables
db-all list-dbs
db-all list-tables -d my_database

# ⏱️ 9. Schedule recurring automated backups
db-all schedule -d my_database --interval 6h
```

<details>
<summary><b>🔍 Expand for In-Depth Command Examples & Guides</b></summary>

### 📦 1. Database Backup (`backup`)
Generates a portable, modular archive of your database.
```bash
# Backup entire MySQL database
db-all backup -t mysql -d app_db -u root -p "secret"

# Backup selected tables only
db-all backup -t postgres -d analytics_db --tables "users,orders,transactions"

# Specify custom backup folder
db-all backup -d app_db -o /var/backups/daily

# Custom ZIP filename, or a single raw gzip dump
db-all backup -d app_db --zip-name app_db_release.zip
db-all backup -d app_db --no-zip --no-compress

# Upload the finished backup and notify Slack
db-all backup -d app_db \
  --upload-url "https://storage.example.com/presigned-put-url" \
  --slack-url "https://hooks.slack.com/services/XXX/YYY/ZZZ"
```

### 🔄 2. Database Restore (`restore`)
Restores databases from modular ZIP archives or standard `.sql` / `.sql.gz` dump files.
```bash
db-all restore -t mysql -d app_db -f ./backups/app_db_2026-10-21.zip
```

### 🔀 3. Live Cross-Engine Migration (`migrate`)
Directly migrates schema and data between different database engines with preflight checks and foreign key dependency resolution:
```bash
# Full migration from MySQL to PostgreSQL
db-all migrate \
  --src "mysql://root:secret@127.0.0.1:3306/legacy_db" \
  --dest "postgres://postgres:password@127.0.0.1:5432/new_db"

# Schema-only migration
db-all migrate --src "sqlite:///app.db" --dest "mysql://root@127.0.0.1:3306/migrated_db" --mode schema-only

# Data-only migration, dropping conflicting target tables first
db-all migrate --src "mysql://root@127.0.0.1:3306/src" --dest "postgres://postgres@127.0.0.1:5432/dest" \
  --mode data-only --on-conflict drop-cascade
```

### 📊 4. Schema & ER Diagram Export (`schema`)
Exports visual database documentation directly into Markdown without dumping row data:
```bash
db-all schema -t postgres -d production_db -o ./docs
```

### ⏱️ 5. Scheduled Backups (`schedule`)
Runs an immediate backup, then repeats it at the given interval until stopped:
```bash
db-all schedule -d app_db --interval 6h
```

### 🌐 6. Turso / libSQL
Cloud databases use an HTTPS libSQL endpoint and an auth token instead of host/port credentials:
```bash
# Token can be embedded in the URI or provided via TURSO_AUTH_TOKEN
db-all backup -t turso \
  --url "libsql://my-db.turso.io?authToken=YOUR_TOKEN"

db-all test-connection -t turso \
  --url "turso://my-db?authToken=YOUR_TOKEN"
```
</details>

---

## 📁 Modular Backup Archive Layout

Unlike monolithic, fragile `.sql` dump files, `db-all` generates modular, structured archives:

```text
📦 my_database_2026-10-21.zip
├── 📄 DB_Structure.sql      # DDL definitions (tables, indices, foreign keys, views)
├── 📊 SCHEMA.md             # Visual Mermaid ER diagram & full data dictionary
└── 📁 data/                 # Isolated per-table data streams
    ├── users.sql
    ├── orders.sql
    └── products.sql
```

Prefer a single file? Pass `--no-zip` to stream a raw dump instead:

```text
📄 my_database_full_2026-10-21T10-30-00-000Z.sql.gz
```

---

## 📊 Database Compatibility Matrix

| Engine | Type Flag | Interactive Discovery | Modular Backup | Direct Restore | Cross-Engine Migration | Mermaid ERD |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **MySQL / MariaDB** | `mysql` | ✅ Auto-detect | ✅ ZIP Archive | ✅ Streaming | ✅ Bidirectional | ✅ Supported |
| **PostgreSQL** | `postgres` | ✅ Auto-detect | ✅ ZIP Archive | ✅ Streaming | ✅ Bidirectional | ✅ Supported |
| **MongoDB** | `mongodb` | ✅ Auto-detect | ✅ BSON/JSON Archive | ✅ Streaming | ✅ Cross-Collection | ✅ Collection Schema |
| **SQLite** | `sqlite` | ✅ File Picker | ✅ ZIP Archive | ✅ Streaming | ✅ Bidirectional | ✅ Supported |
| **Turso / libSQL** | `turso` | ✅ Connection URI | ✅ ZIP or Raw Dump | ✅ Streaming | ✅ SQL Engines | ✅ Supported |

> [!TIP]
> `libsql` is accepted as an alias for the `turso` type flag.

---

## 📋 Configuration Flags

| Flag | Short | Default | Description |
|---|---|---|---|
| `--type` | `-t` | `mysql` | DBMS type: `mysql`, `postgres`, `mongodb`, `sqlite`, `turso` (alias `libsql`) |
| `--url` | `-c` | | Full connection URI (alternative to individual host/user/password flags) |
| `--database` | `-d` | engine default | Database name or SQLite file path |
| `--host` | `-h` | `127.0.0.1` | Database host (or env `DB_HOST`) |
| `--port` | `-P` | engine default | Port (3306 MySQL, 5432 PG, 27017 Mongo, 443 Turso) |
| `--user` | `-u` | `root` / user | Database user (or env `DB_USER`) |
| `--password` | `-p` | `""` | Database password (or env `DB_PASSWORD`) |
| `--tables` | | all | Comma-separated tables for selective backup, restore, or migration |
| `--file` | `-f` | | Path to backup file (`.zip`, `.sql`, `.gz`) for restore |
| `--src` | | | Source URI for preflight/migration (alias `--src-uri`) |
| `--dest` | | | Destination URI for preflight/migration (alias `--dest-uri`) |
| `--mode` | | `full` | Migration mode: `full`, `schema-only`, `data-only` |
| `--on-conflict` | | `drop-cascade` | Migration policy for existing tables: `abort`, `drop-cascade`, `truncate`, `append` |
| `--backup-mode` | | `full` | Archive label embedded in the filename: `full`, `incremental`, `differential` |
| `--zip` / `--no-zip` | | `--zip` | Produce a modular ZIP archive, or a single raw dump file |
| `--zip-name` | `-z` | | Create a modular ZIP backup with a custom filename |
| `--compress` / `--no-compress` | | `--compress` | Toggle gzip compression for raw dump output |
| `--schema` / `--no-schema` | | `--schema` | Toggle SCHEMA.md generation during backup |
| `--upload-url` | | | S3 / GCS presigned PUT URL for cloud storage upload |
| `--slack-url` | | | Slack webhook URL for completion alerts (or env `SLACK_WEBHOOK_URL`) |
| `--interval` | | `24h` | Schedule interval (e.g. `10s`, `30m`, `6h`, `24h`) |
| `--out-dir` | `-o` | `./backups` | Directory for backup archives and logs |
| `--validate` / `--no-validate` | | `--validate` | Toggle the pre-flight connection test before backup |

> [!NOTE]
> Credentials can also be provided via environment variables: `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, and `DB_PASSWORD`. Turso uses `TURSO_DATABASE_NAME` and `TURSO_AUTH_TOKEN` (or `LIBSQL_AUTH_TOKEN`).

---

## 🌐 Official Website & Resources

- 🌍 **Official Website & Docs**: [https://db-all.vercel.app/](https://db-all.vercel.app/)
- 📦 **NPM Registry**: [https://www.npmjs.com/package/db-all](https://www.npmjs.com/package/db-all)

---

<p align="center">
  Made with ❤️ for developers, DevOps engineers, and DBAs.
</p>
