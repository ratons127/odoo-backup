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
