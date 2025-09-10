# Creating a New Site

## Create New Site

This will ask for:
- MariaDB root password (password which you set during `sudo mysql_secure_installation`)
- Administrator password to set (which will be used for frappe desktop login)

```bash
bench new-site msite.local
```

Example session:
```
(menv) ubuntu@ip-172-31-39-119:~/mbench$ bench new-site msite.local
Enter mysql super user [root]:
MySQL root password:

Installing frappe...
Updating DocTypes for frappe        : [========================================] 100%
Set Administrator password:
Updating Dashboard for frappe
msite.local: SystemSettings.enable_scheduler is UNSET
*** Scheduler is disabled ***
(menv) ubuntu@ip-172-31-39-119:~/mbench$
```

## Use a site
```bash
bench use msite.local
```