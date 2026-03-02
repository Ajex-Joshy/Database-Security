## SQL Data Integrity Controls

**Data integrity** means data is correct, valid, and consistent over time.

SQL ensures integrity using:

1. Constraints
2. Keys
3. Transactions
4. Triggers
5. Checks & Rules
6. Index consistency
7. Referential integrity
8. ACID guarantees

---

## 1. Primary Key (Entity Integrity)

Ensures each row is unique and identifiable.

```sql
CREATE TABLE users (
  id INT PRIMARY KEY,
  name VARCHAR(50)
);
```

**Guarantees**

- No duplicate IDs
- No NULL IDs

**Prevents**

- Duplicate records
- Identity confusion

---

## 2. UNIQUE Constraint

Ensures column values are unique.

```sql
CREATE TABLE users (
  email VARCHAR(100) UNIQUE
);
```

**Prevents**

- Duplicate emails
- Duplicate usernames

---

## 3. NOT NULL Constraint

Ensures required data exists.

```sql
CREATE TABLE users (
  name VARCHAR(50) NOT NULL
);
```

**Prevents**

- Missing critical data

---

## 4. CHECK Constraint (Domain Integrity)

Ensures values meet rules.

```sql
CREATE TABLE employees (
  age INT CHECK (age >= 18)
);
```

Only valid ages allowed.

**More examples**

```sql
CHECK (salary > 0)
CHECK (status IN ('active','inactive'))
CHECK (price >= 0)
```

---

## 5. Foreign Key (Referential Integrity)

Ensures relationships remain valid.

```sql
CREATE TABLE orders (
  id INT PRIMARY KEY,
  user_id INT,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

**Guarantees**

- Cannot reference non‑existent user
- No orphan records

---

### Foreign Key Actions (Integrity Controls)

```sql
FOREIGN KEY (user_id)
REFERENCES users(id)
ON DELETE CASCADE
```

**Options**

- CASCADE → delete child rows
- RESTRICT → block delete
- SET NULL → nullify
- NO ACTION

---

## 6. Transactions (Consistency Integrity)

Ensure multiple operations succeed or fail together.

```sql
START TRANSACTION;

UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

COMMIT;
```

If error:

```sql
ROLLBACK;
```

**Prevents**

- Partial updates
- Inconsistent state
- Data corruption

---

## 7. ACID Guarantees (Core Integrity Engine)

SQL databases enforce:

- **Atomicity** → all or nothing
- **Consistency** → rules preserved
- **Isolation** → no interference
- **Durability** → permanent

Integrity relies heavily on ACID.

---

## 8. Triggers (Automated Integrity Enforcement)

Run logic automatically on changes.

```sql
CREATE TRIGGER check_salary
BEFORE INSERT ON employees
FOR EACH ROW
SET NEW.salary = GREATEST(NEW.salary, 0);
```

**Uses**

- Prevent invalid values
- Maintain derived data
- Audit changes

---

## 9. Default Values (Completeness Integrity)

```sql
CREATE TABLE orders (
  status VARCHAR(20) DEFAULT 'pending'
);
```

**Prevents**

- Missing state fields

---

## 10. Index Integrity

Indexes enforce uniqueness and speed constraint checks.

```sql
CREATE UNIQUE INDEX idx_email ON users(email);
```

**Supports**

- UNIQUE constraint
- Fast validation
- Consistent lookup

---

## 11. Referential Actions + Constraints Combined

Full integrity design example:

```sql
CREATE TABLE users (
  id INT PRIMARY KEY,
  email VARCHAR(100) UNIQUE NOT NULL
);

CREATE TABLE orders (
  id INT PRIMARY KEY,
  user_id INT NOT NULL,
  amount DECIMAL(10,2) CHECK (amount >= 0),
  FOREIGN KEY (user_id)
    REFERENCES users(id)
    ON DELETE CASCADE
);
```

**Guarantees**

- Valid user
- Valid amount
- No orphan orders
- Unique users

---

## 12. Application vs Database Integrity

Important concept:

- App validation → user input
- DB constraints → final enforcement

**Database = source of truth**

Never rely only on application validation.

---

## 13. Integrity Violation Examples

**Duplicate key**

```sql
INSERT INTO users VALUES (1,'A');
INSERT INTO users VALUES (1,'B');
```

Error → PK violation

---

**Foreign key violation**

```sql
INSERT INTO orders VALUES (1,999);
```

Error → user does not exist

---

**CHECK violation**

```sql
INSERT INTO employees VALUES (1,-5);
```

Error → CHECK failed

---

## 14. Why Integrity Tools Are Security Tools

Integrity failures can cause:

- Financial errors
- Fraud opportunities
- Data corruption
- Inconsistent reports
- Broken relationships

**Constraints = security controls**

---

## Summary

You now understand SQL integrity tools:

- Primary key
- UNIQUE
- NOT NULL
- CHECK
- Foreign key
- Transactions
- Triggers
- Defaults
- ACID
- Referential integrity
