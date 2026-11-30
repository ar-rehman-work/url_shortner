
# Disaster Recovery Runbook

## 1. Architecture

The URL shortener application consists of:

- Backend: Ruby on Rails
- Frontend: React.js / Vite
- Database: PostgreSQL 17
- Background jobs: Sidekiq
- Cache and queue backend: Redis
- Reverse proxy: Nginx
- Containerization: Docker Compose
- Frontend hosting: Cloudflare Pages
- Backend hosting: Oracle Cloud Infrastructure (OCI)

## 2. Infrastructure

| Resource              | Details                                 |
| --------------------- | --------------------------------------- |
| Production VM         | `129.225.87.239`                      |
| Recovery VM           | `129.225.77.36`                       |
| Application directory | `/home/ubuntu/url_shortner`           |
| OCI region            | `ap-hyderabad-1`                      |
| OCI namespace         | `ax7jwugk5saw`                        |
| OCI bucket            | `url-shortner-db-backups`             |
| Frontend              | `https://url-shortner-anh.pages.dev/` |

Never store private SSH keys, database passwords, or Rails master keys in this repository.

## 3. Backup Strategy

### PostgreSQL backups

- Script: `/home/ubuntu/url_shortner/backup-db.sh`
- Schedule: Daily at 02:00 UTC
- Destination: OCI Object Storage
- Object prefix: `url_shortner_`
- Retention: 30 days

### Docker image backups

- Script: `/home/ubuntu/url_shortner/backup-image.sh`
- Trigger: After successful deployment and health checks
- Destination: OCI Object Storage
- Object prefix: `url_shortner-web_`
- Upload verification: OCI object HEAD request
- Retention: 30 days

### OCI lifecycle rules

| Rule                                | Prefix                | Retention |
| ----------------------------------- | --------------------- | --------- |
| `delete-old-url-shortner-backups` | `url_shortner_`     | 30 days   |
| `delete-old-url-shortner-images`  | `url_shortner-web_` | 30 days   |

Both rules are enabled.

## 4. Recovery Procedure

Perform recovery on the recovery VM, not the production VM.

### Step 1: Connect to recovery VM

Connect using the recovery VM's SSH private key.

```bash
ssh ubuntu@129.225.77.36
```

### Step 2: Inspect available backups

```bash
/home/ubuntu/bin/oci os object list \
  --namespace ax7jwugk5saw \
  --bucket-name url-shortner-db-backups \
  --auth instance_principal \
  --output table
```

Identify the desired database dump and matching Docker image archive.

### Step 3: Download Docker image

```bash
/home/ubuntu/bin/oci os object get \
  --namespace ax7jwugk5saw \
  --bucket-name url-shortner-db-backups \
  --name OBJECT_NAME \
  --file /home/ubuntu/url_shortner-web-recovery.tar.gz \
  --auth instance_principal
```

Replace `OBJECT_NAME` with the actual image backup object name.

### Step 4: Validate and load Docker image

```bash
gzip -t /home/ubuntu/url_shortner-web-recovery.tar.gz

sudo docker image load \
  --input /home/ubuntu/url_shortner-web-recovery.tar.gz
```

### Step 5: Download database backup

```bash
/home/ubuntu/bin/oci os object get \
  --namespace ax7jwugk5saw \
  --bucket-name url-shortner-db-backups \
  --name DATABASE_BACKUP_OBJECT \
  --file /home/ubuntu/database-recovery.dump \
  --auth instance_principal
```

### Step 6: Restore database

Restore only into the recovery VM's database.

Inspect the database configuration and existing database before restoration. Use `pg_restore` with the recovery database credentials and the appropriate database name.

Never restore into production as part of a recovery test.

### Step 7: Start application

From `/home/ubuntu/url_shortner`:

```bash
sudo docker compose up -d
```

Inspect service status:

```bash
sudo docker compose ps
```

Inspect logs:

```bash
sudo docker compose logs --tail=100 web worker nginx
```

### Step 8: Verify health

```bash
curl -i http://127.0.0.1/api/v1/up
```

Expected result:

```text
HTTP/1.1 200 OK
```

Also verify frontend login, URL creation, and click tracking.

## 5. Recovery Environment

The recovery VM must have:

- Docker and Docker Compose
- Application repository
- Recovery-specific `.env`
- Valid Rails master key
- OCI CLI
- Instance principal access to backup objects
- PostgreSQL and Redis persistent volumes

Keep `.env` permissions restricted:

```bash
chmod 600 .env
```

Do not copy production database passwords into recovery configuration unnecessarily.

## 6. Recovery Safety Checklist

- [ ] Confirm production and recovery VM identities.
- [ ] Confirm the selected database backup.
- [ ] Confirm the selected Docker image backup.
- [ ] Verify image archive integrity.
- [ ] Restore database only on recovery VM.
- [ ] Verify application health.
- [ ] Verify login and URL creation.
- [ ] Verify Sidekiq and Redis.
- [ ] Keep production traffic unchanged during testing.
- [ ] Document the recovery test date and results.

## 7. Important Safety Rules

1. Never run `docker compose down -v` during recovery.
2. Never delete production database volumes.
3. Never expose `.env`, SSH keys, or Rails master keys.
4. Never change DNS or frontend backend URLs during a recovery test.
5. Do not assume a backup is valid until restoration has been tested.
6. Keep recovery testing isolated from production.

## 8. Last Verified Recovery Test

Date: November 30, 2026

Results:

- OCI Docker image download: Successful
- Archive integrity check: Successful
- Docker image restoration: Successful
- Production and recovery image IDs: Exact match
- Recovery application health: HTTP 200
- OCI database backup retention: 30 days
- OCI Docker image retention: 30 days

The automated Docker image backup was verified end to end.
