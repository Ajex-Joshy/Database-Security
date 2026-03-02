# MySQL Authentication and Authorization

This section explains how to enable authentication, manage users and roles, and implement Role-Based Access Control (RBAC) in MySQL.

---

# a. Configure Database Authentication

## Enable Authentication Mechanisms for SQL Databases (MySQL)

MySQL enforces authentication by requiring users to connect with a username and password. Security depends on properly configured accounts and authentication plugins.

### Check Existing Authentication Plugins

```sql
SELECT user, host, plugin FROM mysql.user;
```

Common plugins:

- `caching_sha2_password` (default, strong)
- `mysql_native_password` (legacy)
- `auth_socket` (local OS auth)

---

## Create Secure Authenticated Users

```sql
CREATE USER 'appUser'@'%' IDENTIFIED BY 'StrongAppPass123!';
```

Restrict host when possible:

```sql
CREATE USER 'appUser'@'10.0.0.%' IDENTIFIED BY 'StrongAppPass123!';
```

---

## Enforce Secure Authentication Practices

- Use strong passwords
- Restrict host access
- Disable anonymous users
- Remove test databases
- Require TLS for remote access

Remove anonymous users:

```sql
DELETE FROM mysql.user WHERE user='';
FLUSH PRIVILEGES;
```

---

# b. Manage Users and Roles

## i. Create Database Users with Limited Privileges

Grant only required permissions.

```sql
CREATE USER 'appUser'@'10.0.0.%' IDENTIFIED BY 'StrongAppPass123!';
GRANT SELECT, INSERT, UPDATE, DELETE ON appdb.* TO 'appUser'@'10.0.0.%';
```

Avoid global privileges like `ALL PRIVILEGES`.

---

## ii. Separate Application Users and Administrative Users

**Application user:** limited to app database

```sql
CREATE USER 'appUser'@'10.0.0.%' IDENTIFIED BY 'StrongAppPass123!';
GRANT SELECT, INSERT, UPDATE, DELETE ON appdb.* TO 'appUser'@'10.0.0.%';
```

**Administrative user:** management privileges

```sql
CREATE USER 'dbAdmin'@'10.0.0.%' IDENTIFIED BY 'AdminPass123!';
GRANT ALL PRIVILEGES ON *.* TO 'dbAdmin'@'10.0.0.%' WITH GRANT OPTION;
```

Never use admin accounts in applications.

---

## iii. Apply Principle of Least Privilege

Examples:

**Read-only reporting user**

```sql
CREATE USER 'reportUser'@'10.0.0.%' IDENTIFIED BY 'ReportPass123!';
GRANT SELECT ON appdb.* TO 'reportUser'@'10.0.0.%';
```

**Service with limited write**

```sql
GRANT SELECT, INSERT ON appdb.orders TO 'orderService'@'10.0.0.%';
```

---

# c. Implement Role-Based Access Control (RBAC)

MySQL supports roles to group privileges and assign them to users.

---

## i. Define Roles Based on Job Responsibilities

Create roles:

```sql
CREATE ROLE 'app_read';
CREATE ROLE 'app_write';
CREATE ROLE 'app_admin';
```

Assign privileges to roles:

```sql
GRANT SELECT ON appdb.* TO 'app_read';
GRANT INSERT, UPDATE, DELETE ON appdb.* TO 'app_write';
GRANT ALL PRIVILEGES ON appdb.* TO 'app_admin';
```

---

## ii. Assign Read, Write, and Admin Roles Appropriately

Grant roles to users:

```sql
GRANT 'app_read' TO 'reportUser'@'10.0.0.%';
GRANT 'app_write' TO 'appUser'@'10.0.0.%';
GRANT 'app_admin' TO 'dbAdmin'@'10.0.0.%';
```

Set default role:

```sql
SET DEFAULT ROLE 'app_write' TO 'appUser'@'10.0.0.%';
```

---

## iii. Test Access Restrictions for Unauthorized Users

Login as read-only user:

```sql
-- connect as reportUser
INSERT INTO appdb.orders VALUES (1,'test');
```

Expected: **permission denied error**

Test admin-only action:

```sql
DROP TABLE appdb.orders;
```

Should fail for non-admin users.

---

# Security Best Practices for MySQL Auth

- Use `caching_sha2_password`
- Enforce TLS (`REQUIRE SSL`)
- Restrict host/IP access
- Rotate credentials
- Avoid root usage in apps
- Audit privileges regularly
- Disable remote root login

Example TLS requirement:

```sql
ALTER USER 'appUser'@'10.0.0.%' REQUIRE SSL;
```

---

# Summary

MySQL security relies on:

- Authentication → verified user identity
- Authorization → granted privileges
- RBAC → role-based privilege grouping

Secure deployments enforce least privilege, role separation, and restricted access boundaries.
