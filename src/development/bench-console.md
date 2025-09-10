# Using Bench Console

## Open console
```bash
bench --site mysite.localhost console
```

## Basic Examples
```python
frappe.get_doc("User", "Administrator").full_name

user = frappe.get_doc("User", "test@example.com")
user.enabled = 0
user.save()
frappe.db.commit()
```