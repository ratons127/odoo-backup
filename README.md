# odoo-backup

• To restore from the safer app backup, you use two parts:

  1. Restore the app files/config
  2. Restore the app server’s local PostgreSQL dump if you need that local DB

  For your live Odoo, the main production database is on 103.149.105.254, so the most important restore is usually:

  - app backup from odoo-app
  - DB backup from pgdb

  App restore
  From S3, download the app backup set, for example:

  - app-files.tar.gz
  - manifest.txt

  Then extract app-files.tar.gz onto the app server / as root. It contains:

  - /opt/odoo19/betopia_group_live
  - /opt/odoo19/odoo/debian/odoo.conf
  - /opt/odoo19/.local/share/Odoo/filestore
  - /etc/nginx
  - /etc/postgresql
  - /etc/systemd/system/odoo19.service

  Typical restore flow on 103.149.105.253:

  sudo su -
  mkdir -p /restore/app
  cd /restore/app
  aws s3 cp s3://erp-betopia-data/backups/odoo-app/2026/03/17/20260317T093010Z/app-files.tar.gz .
  tar -xzf app-files.tar.gz -C /
  systemctl daemon-reload
  systemctl restart nginx
  systemctl restart odoo19

  App server local DB restore
  If you need the app server’s local Postgres DB (mig), restore from:

  - db-mig.dump.gz
  - db-postgres.dump.gz
  - postgres-globals.sql.gz

  Example:

  sudo su -
  cd /restore/app
  aws s3 cp s3://erp-betopia-data/backups/odoo-app/2026/03/17/20260317T093010Z/db-mig.dump.gz .
  aws s3 cp s3://erp-betopia-data/backups/odoo-app/2026/03/17/20260317T093010Z/postgres-globals.sql.gz .
  gunzip -c postgres-globals.sql.gz | sudo -u postgres psql
  createdb -U postgres mig_restored
  gunzip -c db-mig.dump.gz | pg_restore -U postgres -d mig_restored

  Main production DB restore
  Your real live Odoo DB is on 103.149.105.254, so in a disaster recovery case you would usually restore:

  - app files from odoo-app
  - production DB from pgdb

  Example for betopia_live on 103.149.105.254:

  sudo su -
  mkdir -p /restore/db
  cd /restore/db
  aws s3 cp s3://erp-betopia-data/backups/pgdb/2026/03/17/20260317T093006Z/db-betopia_live.dump.gz .
  aws s3 cp s3://erp-betopia-data/backups/pgdb/2026/03/17/20260317T093006Z/postgres-globals.sql.gz .
  gunzip -c postgres-globals.sql.gz | sudo -u postgres psql
  sudo -u postgres createdb betopia_live_restored
  gunzip -c db-betopia_live.dump.gz | sudo -u postgres pg_restore -d betopia_live_restored

  Important restore order

  1. Restore DB first on the DB server
  2. Restore filestore on the app server
  3. Restore Odoo config/custom addons
  4. Start nginx and Odoo
  5. Test login, attachments, and core workflows


<br>
<br>
<br>
<br>



# Betopia Backup Restore Guide

This guide explains how to restore the current backup setup for:

- App server: `103.149.105.253`
- DB server: `103.149.105.254`
- S3 bucket: `s3://erp-betopia-data/backups/`

## Current Backup Model

### App backup
Stored under:

- `s3://erp-betopia-data/backups/odoo-app/YYYY/MM/DD/TIMESTAMP/`

Files:

- `app-files.tar.gz`
- `db-mig.dump.gz`
- `db-postgres.dump.gz`
- `postgres-globals.sql.gz`
- `manifest.txt`

This backup contains:

- Custom addons: `/opt/odoo19/betopia_group_live`
- Odoo config: `/opt/odoo19/odoo/debian/odoo.conf`
- Odoo filestore: `/opt/odoo19/.local/share/Odoo/filestore`
- nginx config
- PostgreSQL config on app server
- Odoo service unit
- Local app-server PostgreSQL logical dumps

### DB backup
Stored under:

- `s3://erp-betopia-data/backups/pgdb/YYYY/MM/DD/TIMESTAMP/`

Files:

- `db-betopia_live.dump.gz`
- `db-final_db.dump.gz`
- `db-hr.dump.gz`
- `db-postgres.dump.gz`
- `postgres-globals.sql.gz`
- `server-config.tar.gz`
- `manifest.txt`

This is the main production database backup.

## Important Restore Rule

For a full production restore, restore both:

1. DB backup from `pgdb`
2. App backup from `odoo-app`

Reason:

- Database dump restores business data
- Filestore restores attachments, documents, and images
- App files restore custom modules and runtime config

## Recommended Restore Order

1. Restore PostgreSQL on `103.149.105.254`
2. Restore app files and filestore on `103.149.105.253`
3. Restart services
4. Test login, attachments, and key workflows

## 1. Restore Main Production Database

SSH to DB server:

```bash
ssh wrt@103.149.105.254
sudo su -
```

Create a restore workspace:

```bash
mkdir -p /restore/db
cd /restore/db
```

Download backup files from S3:

```bash
aws s3 cp s3://erp-betopia-data/backups/pgdb/2026/03/17/20260317T093006Z/db-betopia_live.dump.gz .
aws s3 cp s3://erp-betopia-data/backups/pgdb/2026/03/17/20260317T093006Z/postgres-globals.sql.gz .
```

Restore PostgreSQL globals:

```bash
gunzip -c postgres-globals.sql.gz | sudo -u postgres psql
```

### Safe test restore

Restore into a test database first:

```bash
sudo -u postgres createdb betopia_live_restored
gunzip -c db-betopia_live.dump.gz | sudo -u postgres pg_restore -d betopia_live_restored
```

### Production overwrite restore

Only run this if you want to replace the live database:

```bash
sudo -u postgres psql -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname='betopia_live';"
sudo -u postgres dropdb betopia_live
sudo -u postgres createdb betopia_live
gunzip -c db-betopia_live.dump.gz | sudo -u postgres pg_restore -d betopia_live
```

## 2. Restore App Server Files

SSH to app server:

```bash
ssh wrt@103.149.105.253
sudo su -
```

Create a restore workspace:

```bash
mkdir -p /restore/app
cd /restore/app
```

Download the app backup:

```bash
aws s3 cp s3://erp-betopia-data/backups/odoo-app/2026/03/17/20260317T093010Z/app-files.tar.gz .
```

Extract it to root:

```bash
tar -xzf app-files.tar.gz -C /
```

Reload and restart services:

```bash
systemctl daemon-reload
systemctl restart nginx
systemctl restart odoo19
```

## 3. Restore Local App-Server Database If Needed

This is only for the app server local PostgreSQL, not the main production DB.

Download local DB backup files:

```bash
cd /restore/app
aws s3 cp s3://erp-betopia-data/backups/odoo-app/2026/03/17/20260317T093010Z/db-mig.dump.gz .
aws s3 cp s3://erp-betopia-data/backups/odoo-app/2026/03/17/20260317T093010Z/postgres-globals.sql.gz .
```

Restore:

```bash
gunzip -c postgres-globals.sql.gz | sudo -u postgres psql
sudo -u postgres createdb mig_restored
gunzip -c db-mig.dump.gz | sudo -u postgres pg_restore -d mig_restored
```

## 4. Post-Restore Validation

After restore, verify:

1. Odoo login works
2. Attachments and documents open correctly
3. Custom modules load correctly
4. Main workflows work:
   - sales
   - accounting
   - HR
   - portal login if used

Useful checks:

```bash
systemctl status postgresql
systemctl status nginx
systemctl status odoo19
curl -I https://erp.betopiagroup.com/web/login
```

## Notes

- If you restore the DB without the filestore, attachments may be missing.
- If you restore the app files without the DB, the system will not have the expected data.
- The latest known good app backup path used in this guide:
  - `backups/odoo-app/2026/03/17/20260317T093010Z/`
- The latest known good DB backup path used in this guide:
  - `backups/pgdb/2026/03/17/20260317T093006Z/`


