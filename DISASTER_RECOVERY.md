# Disaster Recovery Runbook

## 1. Architecture

The application consists of:

- **Backend:** Ruby on Rails API
- **Frontend:** React.js application hosted on Cloudflare Pages
- **Database:** PostgreSQL
- **Background jobs:** Sidekiq
- **Cache and job storage:** Redis
- **Reverse proxy:** Nginx
- **Infrastructure:** Oracle Cloud Infrastructure (OCI) VM
- **Backup storage:** OCI Object Storage

Production and recovery environments are maintained separately. Recovery testing must not modify production data or interrupt production traffic.

## 2. Infrastructure

| Resource              | Details                                 |
| --------------------- | --------------------------------------- |
| Production VM         | `129.225.87.239`                      |
| Recovery VM           | `129.225.77.36`                       |
| Application directory | `/home/ubuntu/url_shortner`           |
| Frontend              | `https://url-shortner-anh.pages.dev/` |
| Database              | PostgreSQL 17                           |
| Database name         | `url_shortner_production`             |
| OCI region            | `ap-hyderabad-1`                      |
| OCI bucket            | `url-shortner-db-backups`             |

Both VMs use Docker Compose to run the application services.

## 3. Backup Strategy

### Database backups

- PostgreSQL database backups are generated daily.
- Backups are stored in OCI Object Storage.
- Database backup filenames use the `url_shortner_` prefix.
- Backups are retained for 30 days through an OCI lifecycle rule.

### Docker image backups

- The production Docker image is backed up automatically after a successful deployment.
- The image is exported, compressed, and uploaded to OCI Object Storage.
- Image backup filenames use the `url_shortner-web_` prefix.
- Image backups are retained for 30 days through an OCI lifecycle rule.

### OCI lifecycle rules

The bucket has the following lifecycle rules:

| Rule                 | Object prefix         | Retention |
| -------------------- | --------------------- | --------- |
| Database backups     | `url_shortner_`     | 30 days   |
| Docker image backups | `url_shortner-web_` | 30 days   |

These rules automatically delete objects older than the configured retention period.

## 4. Recovery Procedure

Perform recovery testing on the recovery VM only.

### Step 1: Connect to the recovery VM

Run this from your local terminal:

```bash
ssh ubuntu@129.225.77.36
```

Once connected, enter the application directory:

```bash
cd /home/ubuntu/url_shortner
```

### Step 2: Inspect available backups

List the available objects in OCI Object Storage:

```bash
/home/ubuntu/bin/oci os object list \
  --bucket-name url-shortner-db-backups \
  --namespace ax7jwugk5saw \
  --region ap-hyderabad-1 \
  --auth instance_principal \
  --all \
  --output table
```

Identify:

- The latest valid database backup (`url_shortner_...dump`)
- The Docker image backup (`url_shortner-web_...tar.gz`)

Use the matching image and database backup appropriate for the recovery test.

### Step 3: Download Docker image

Set the image backup filename to the object you selected:

```bash
IMAGE_BACKUP="url_shortner-web_YYYY-MM-DD_HH-MM-SS.tar.gz"
```

Download it:

```bash
/home/ubuntu/bin/oci os object get \
  --bucket-name url-shortner-db-backups \
  --namespace ax7jwugk5saw \
  --region ap-hyderabad-1 \
  --auth instance_principal \
  --name "$IMAGE_BACKUP" \
  --file "/home/ubuntu/$IMAGE_BACKUP"
```

Replace the placeholder with the actual filename.

### Step 4: Validate and load Docker image

Validate the compressed archive:

```bash
gzip -t "/home/ubuntu/$IMAGE_BACKUP"
```

Load the image:

```bash
sudo docker image load -i "/home/ubuntu/$IMAGE_BACKUP"
```

Verify that the image is available:

```bash
sudo docker images url_shortner-web
```

The recovery VM should use the restored image rather than building a new image.

### Step 5: Download database backup

Set the database backup filename to the object you selected:

```bash
DB_BACKUP="url_shortner_YYYY-MM-DD_HH-MM-SS.dump"
```

Download it:

```bash
/home/ubuntu/bin/oci os object get \
  --bucket-name url-shortner-db-backups \
  --namespace ax7jwugk5saw \
  --region ap-hyderabad-1 \
  --auth instance_principal \
  --name "$DB_BACKUP" \
  --file "/home/ubuntu/$DB_BACKUP"
```

Check the downloaded file:

```bash
file "/home/ubuntu/$DB_BACKUP"
```

The backup should be identified as a PostgreSQL custom database dump.

### Step 6: Restore database on recovery VM

**Warning:** The following restore operation replaces database objects. Run it only against the recovery VM database. Never run this recovery-test procedure against production.

First, confirm the machine and database service:

```bash
hostname
sudo docker compose ps db
```

Copy the backup into the recovery database container:

```bash
sudo docker compose cp "/home/ubuntu/$DB_BACKUP" db:/tmp/recovery.dump
```

Restore the database using the recovery container's configured credentials:

```bash
sudo docker compose exec -T db sh -c \
  'pg_restore -U "$POSTGRES_USER" -d "$POSTGRES_DB" --clean --if-exists --no-owner /tmp/recovery.dump'
```

Verify the restored application data:

```bash
sudo docker compose exec web bin/rails runner \
  'puts "Users: #{User.count}"; puts "Short URLs: #{ShortUrl.count}"; puts "Click events: #{ClickEvent.count}"'
```

Compare the results with the expected data from the selected backup.

### Step 7: Start application

Start the application services on the recovery VM:

```bash
sudo docker compose up -d
```

Inspect service status:

```bash
sudo docker compose ps
```

Check application logs if any service is unhealthy:

```bash
sudo docker compose logs --tail=100 web
```

Check worker logs if needed:

```bash
sudo docker compose logs --tail=100 worker
```

### Step 8: Verify health

Check the Rails health endpoint locally on the recovery VM:

```bash
curl -i http://127.0.0.1/api/v1/up
```

Expected result:

```text
HTTP/1.1 200 OK
```

Confirm that:

- The web container is running.
- The worker container is running.
- PostgreSQL is healthy.
- Redis is healthy.
- The Rails health endpoint returns HTTP 200.
- Restored application records are accessible.

Do not change production DNS, traffic routing, or deployment configuration during a recovery test.

## 5. Recovery Environment

The recovery VM has its own:

- Docker Compose services
- PostgreSQL database volume
- Redis service
- Environment configuration
- Rails master key
- Application credentials

The recovery environment uses its own database and service credentials. Do not copy the production `.env` file over the recovery environment.

The production Rails master key is required to decrypt the application's Rails credentials. It must be transferred and stored securely.

Never commit `.env`, credentials, master keys, database passwords, or other secrets to Git.

## 6. Recovery Safety Checklist

Before starting recovery:

- [ ] Confirm that you are connected to the recovery VM.
- [ ] Confirm the application directory.
- [ ] Identify the correct database backup.
- [ ] Identify the matching Docker image backup.
- [ ] Verify the downloaded image archive.
- [ ] Verify the database dump format.
- [ ] Confirm that recovery environment variables are configured.

After recovery:

- [ ] Confirm all Docker Compose services are running.
- [ ] Confirm PostgreSQL and Redis are healthy.
- [ ] Confirm Rails returns HTTP 200.
- [ ] Confirm restored records are accessible.
- [ ] Confirm background worker is running.
- [ ] Record the recovery test results.

## 7. Important Safety Rules

1. Perform recovery testing only on the recovery VM.
2. Never restore a backup into the production database during a recovery test.
3. Never delete production database volumes.
4. Never run `docker compose down -v` as part of recovery testing.
5. Do not overwrite the recovery `.env` file with production configuration.
6. Do not expose application secrets or credentials.
7. Do not change production DNS or traffic routing during a recovery test.
8. Verify backups before relying on them for recovery.

## 8. Last Verified Recovery Test

**Date:** November 30, 2026

The following recovery checks were completed:

- Downloaded the Docker image backup from OCI Object Storage.
- Validated the compressed Docker image archive using `gzip -t`.
- Loaded the Docker image successfully.
- Confirmed the restored Docker image ID matched the production image ID.
- Downloaded the PostgreSQL custom-format database backup.
- Restored the database on the recovery VM.
- Verified restored application records.
- Started the recovery application services.
- Confirmed the Rails health endpoint returned HTTP 200.

The recovery test was performed on the separate recovery VM without modifying the production database.
