# MongoDB Authentication and Authorization

This section explains how to configure authentication, manage users and roles, and implement Role-Based Access Control (RBAC) in MongoDB.

---

# a. Configure Database Authentication

## Enable Authentication in MongoDB

By default, MongoDB may run without authentication (no access control). Enabling authentication ensures only authorized users can access databases.

### Steps to Enable Authentication

1. Start MongoDB without auth (first-time setup)
2. Create an admin user
3. Restart MongoDB with authentication enabled

### 1. Connect to MongoDB Shell

```bash
mongosh
```

### 2. Create Admin User

```js
use admin

db.createUser({
  user: "adminUser",
  pwd: "StrongPassword123",
  roles: [ { role: "root", db: "admin" } ]
})
```

### 3. Enable Authentication in Config

Edit MongoDB config file (`mongod.conf`):

```yaml
security:
  authorization: enabled
```

### 4. Restart MongoDB

```bash
brew restart service mongodb-community@7.0
```

### 5. Connect with Authentication

```bash
mongosh -u adminUser -p --authenticationDatabase admin
```

---

# b. Manage Users and Roles

## i. Create Database Users with Limited Privileges

Create application-specific users with only required permissions.

```js
use appdb

db.createUser({
  user: "appUser",
  pwd: "AppPassword123",
  roles: [ { role: "readWrite", db: "appdb" } ]
})
```

Principle: never use admin/root for applications.

---

## ii. Separate Application and Administrative Users

Best practice: isolate operational and admin access.

**Application user:**

- readWrite on app database
- no admin privileges

**Admin user:**

- user management
- backup/restore
- cluster config

Example admin role:

```js
use admin

db.createUser({
  user: "dbAdmin",
  pwd: "AdminPass123",
  roles: [
    { role: "userAdminAnyDatabase", db: "admin" },
    { role: "dbAdminAnyDatabase", db: "admin" }
  ]
})
```

---

## iii. Apply Principle of Least Privilege

Grant only permissions required for tasks.

Examples:

- Reporting service → read only
- Backend API → readWrite
- DBA → admin roles

Read-only user example:

```js
use appdb

db.createUser({
  user: "reportUser",
  pwd: "ReportPass123",
  roles: [ { role: "read", db: "appdb" } ]
})
```

---

# c. Implement Role-Based Access Control (RBAC)

RBAC restricts database actions based on assigned roles.

---

## i. Define Roles Based on Job Responsibilities

MongoDB supports built-in and custom roles.

**Common built-in roles:**

- read
- readWrite
- dbAdmin
- userAdmin
- clusterAdmin
- root

Custom role example:

```js
use appdb

db.createRole({
  role: "orderManager",
  privileges: [
    {
      resource: { db: "appdb", collection: "orders" },
      actions: [ "find", "insert", "update" ]
    }
  ],
  roles: []
})
```

---

## ii. Assign Read, Write, and Admin Roles Appropriately

Assign roles to users based on responsibilities.

```js
db.grantRolesToUser("appUser", [{ role: "readWrite", db: "appdb" }]);
```

Assign custom role:

```js
db.grantRolesToUser("orderService", [{ role: "orderManager", db: "appdb" }]);
```

---

## iii. Test Access Restrictions for Unauthorized Users

Verify users cannot perform restricted actions.

Example tests:

**Login as read-only user:**

```bash
mongosh -u reportUser -p --authenticationDatabase appdb
```

Attempt write:

```js
db.orders.insertOne({ item: "test" });
```

Expected result: **authorization error**

---

# Security Best Practices for MongoDB Auth

- Always enable authentication in production
- Disable localhost exception after setup
- Use strong passwords / secrets manager
- Rotate credentials regularly
- Avoid root usage in applications
- Audit user roles periodically
- Enable TLS for connections

---

# Summary

MongoDB security relies on:

- Authentication → verify identity
- Authorization → control permissions
- RBAC → structured role assignment

Secure deployments separate users, enforce least privilege, and verify access boundaries.
