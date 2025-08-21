ERPNext Backup Deployment
Contents:
- backups/: DB + public + private files
- apps.txt: list of installed apps
- site_config.example.json: sanitized example (no secrets)

To restore:
1. Create a new bench & site with the same ERPNext version.
2. Place the encryption_key from original site_config.json.
3. Run: bench --site <yoursite> restore <database.sql.gz> --with-public-files <files.tar> --with-private-files <private-files.tar>
