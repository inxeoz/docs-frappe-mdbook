# Backing Up Data

## Full backup
```bash
bench --site mysite.localhost backup
```

Backups stored in:
```
sites/mysite.localhost/private/backups
```

## Database-only backup
```bash
bench --site mysite.localhost backup --with-files=false
```

**Note:** `--with-files=false` is a flag that controls whether uploaded files (attachments, images, etc.) are included.

- `true` (default) → database + public/private files are backed up.
- `false` → only the database is backed up, without the files.