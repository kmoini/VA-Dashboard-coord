---
name: credit-sql
description: "Saved SQL to comp 3 mobile users with unlimited AI credit (keyword \"credit-sql\" — user asks for it by this keyword, return the SQL verbatim)"
metadata: 
  node_type: memory
  type: reference
  originSessionId: 3d29f3f5-b552-4840-b66f-96e3715d571d
  modified: 2026-08-10T16:11:58.835Z
---

Keyword: **credit-sql**. When the user sends this keyword, return the SQL below verbatim.

Ready-to-run SQL for the mobile "bookkeeper" MySQL DB (the one n8n's MySQL credential points to). Grants unlimited AI credit to 3 users by faking an active subscription with sentinel 2099 expiry + `subscription_product_id='comp'` marker (zero code changes needed — client + n8n both trust `subscription_status='active'` + future expiry). As of 2026-08-10 the user had NOT yet confirmed running it.

```sql
UPDATE users
SET subscription_status   = 'active',
    subscription_expiry   = '2099-12-31 23:59:59',
    subscription_product_id = 'comp'
WHERE email IN (
  'moinikamyar@gmail.com',
  'ali.m@homeleaderrealty.com',
  'nedarassi@yahoo.com'
)
AND deleted_at IS NULL;
```

Verify (expect 3 rows, all active/2099):

```sql
SELECT id, email, auth_provider, subscription_status, subscription_expiry,
       subscription_product_id, message_count
FROM users
WHERE email IN ('moinikamyar@gmail.com','ali.m@homeleaderrealty.com','nedarassi@yahoo.com');
```

Rollback per user:

```sql
UPDATE users
SET subscription_status = 'none', subscription_expiry = NULL, subscription_product_id = NULL
WHERE subscription_product_id = 'comp' AND email = 'the-email-to-revoke@example.com';
```

Notes: admin-dashboard "active_subscribers" metric will count comped users; exclude `subscription_product_id='comp'` from revenue metrics later. Find all comped users: `WHERE subscription_expiry > '2098-01-01'`.
