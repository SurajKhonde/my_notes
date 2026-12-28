# PostgreSQL Developer Handbook

## Phase 1 — Practical SQL

**Target:** Backend developers who want to master PostgreSQL progressively, from practical SQL to production database engineering.

**Learning approach:** Understand the concept, learn the syntax, practise it, and move forward. Advanced internals and performance trade-offs are covered in later phases.

> Examples target PostgreSQL 17. SQL statements run inside a SQL client; commands beginning with a backslash are specific to `psql`. Destructive or schema-changing examples are for practice, not a script to run from top to bottom.

## Learning roadmap

| Phase | Focus | Topics |
|---|---|---|
| 1 | Practical SQL | Setup, databases, schemas, data types, DDL, CRUD, filters, constraints, relationships, JOINs, aggregation, subqueries, CTEs, window functions, views, JSONB and arrays |
| 2 | Backend integration | node-postgres, parameterized queries, pooling, Prisma, migrations, prepared statements, timeouts, bulk inserts and COPY |
| 3 | Database design | Normalization, denormalization, natural and surrogate keys, BIGINT vs UUID, multi-tenancy, financial data, audit tables, schema evolution |
| 4 | Transactions and concurrency | ACID, isolation levels, MVCC, race conditions, row locks, optimistic/pessimistic locking, deadlocks, advisory locks, savepoints |
| 5 | Indexing | B-Tree, Hash, GIN, GiST, BRIN, composite, partial, expression and covering indexes, selectivity, index overhead |
| 6 | Query performance | Query planner, EXPLAIN, EXPLAIN ANALYZE, buffers, join algorithms, cardinality, N+1 queries, cursor pagination, pg_stat_statements |
| 7 | PostgreSQL internals | Server processes, connection lifecycle, pages, tuples, heap, shared buffers, WAL, checkpoints, VACUUM, TOAST, bloat, crash recovery |
| 8 | Scaling and availability | Partitioning, replication, replicas, lag, failover, CDC, PgBouncer, sharding, integration with caches and messaging |
| 9 | Security and production | Roles, permissions, RLS, TLS, pg_hba.conf, auditing, backups, PITR, safe deployments, monitoring, AWS RDS |

**Current progress:** Phase 1 covered. Next: Node.js integration using `pg`.

## Contents

1. [PostgreSQL fundamentals](#1-postgresql-fundamentals)
2. [Local setup: Ubuntu or Docker](#2-local-setup-ubuntu-or-docker)
3. [Databases and schemas](#3-databases-and-schemas)
4. [Data types and table creation](#4-data-types-and-table-creation)
5. [ALTER TABLE and data removal](#5-alter-table-and-data-removal)
6. [CRUD operations](#6-crud-operations)
7. [Filtering, sorting and pagination](#7-filtering-sorting-and-pagination)
8. [Constraints and keys](#8-constraints-and-keys)
9. [Table relationships](#9-table-relationships)
10. [SQL JOINs](#10-sql-joins)
11. [Aggregate functions](#11-aggregate-functions)
12. [Subqueries and CTEs](#12-subqueries-and-ctes)
13. [Window functions](#13-window-functions)
14. [Views and materialized views](#14-views-and-materialized-views)
15. [JSON, JSONB and arrays](#15-json-jsonb-and-arrays)
16. [Quick reference and practice](#16-quick-reference-and-practice)

---

## 1. PostgreSQL fundamentals

PostgreSQL is an open-source **object-relational database management system (ORDBMS)**. It manages structured data, SQL queries, concurrent access, integrity, transactions and durability.

- **Relational:** Tables, rows, columns, relationships and constraints.
- **Object-relational:** Relational capabilities plus an extensible type system, composite types, custom functions and operators, and other object-like features.

A composite type example:

```sql
CREATE TYPE address AS (
    city TEXT,
    country TEXT,
    postal_code TEXT
);

CREATE TABLE contact_examples (
    id INTEGER PRIMARY KEY,
    name TEXT,
    home_address address
);

INSERT INTO contact_examples
VALUES (1, 'Alex', ROW('Dubai', 'UAE', '00000'));

SELECT (home_address).city FROM contact_examples;
```

This does not mean PostgreSQL stores JavaScript objects directly.

### Why PostgreSQL?

MySQL and PostgreSQL are both mature relational databases. PostgreSQL is especially useful when a workload benefits from advanced SQL, partial and specialized indexes, JSONB, row-level security, or extensibility.

| Capability | Responsibility |
|---|---|
| ACID | Reliable transactions |
| MVCC | Concurrent access using row versions |
| Constraints | Enforce data integrity |
| Indexes | Support efficient retrieval |
| WAL | Durability and crash recovery |
| Replication | Additional copies and availability |
| JSONB | Queryable, flexible JSON data |

### Basic architecture

```text
PostgreSQL server / cluster
├── Database: ecommerce
│   ├── Schema: public
│   │   ├── Table: users
│   │   └── Table: orders
│   └── Schema: inventory
│       └── Table: products
└── Database: learning_db
    └── Schema: public
```

- **Cluster:** Collection of databases managed by a PostgreSQL server instance; not necessarily multiple machines.
- **Database:** Isolated collection of schemas and database objects.
- **Schema:** Namespace that organizes objects within a database.
- **Table:** Stores records in rows and columns.

A connection targets a particular database. Schemas in the same database can participate in the same queries and transactions.

---

## 2. Local setup: Ubuntu or Docker

Choose **one** setup. Docker is convenient for starting/stopping services manually while retaining data.

### Option A — Native Ubuntu installation

Check whether PostgreSQL already exists:

```bash
psql --version
sudo systemctl status postgresql
pg_lsclusters
```

Install and start it if necessary:

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib -y
sudo systemctl enable --now postgresql
pg_isready
```

Expected readiness output (default port):

```text
/var/run/postgresql:5432 - accepting connections
```

Open the interactive SQL terminal:

```bash
sudo -u postgres psql
```

Inside psql:

```sql
SELECT version();
CREATE USER developer CREATEDB;
```

Set the role's password interactively:

```text
\password developer
```

```sql
CREATE DATABASE learning_db OWNER developer;
```

Exit using `\q`, then connect:

```bash
psql -h localhost -p 5432 -U developer -d learning_db
```

`CREATEDB` lets this local learning role create more databases. Production application roles should normally have narrower privileges.

Optional desktop GUI: DBeaver Community.

```bash
sudo snap install dbeaver-ce --classic
```

Use host `localhost`, port `5432`, database `learning_db`, user `developer` and your password.

### Option B — Docker Compose (recommended for these exercises)

Requires Docker Engine and the Docker Compose plugin.

```bash
mkdir -p ~/postgres-learning
cd ~/postgres-learning
nano compose.yaml
```

```yaml
services:
  postgres:
    image: postgres:17
    container_name: postgres-learning
    environment:
      POSTGRES_USER: developer
      POSTGRES_PASSWORD: local_dev_password
      POSTGRES_DB: learning_db
    ports:
      - "127.0.0.1:5433:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  pgadmin:
    image: dpage/pgadmin4:9
    container_name: pgadmin-learning
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@example.com
      PGADMIN_DEFAULT_PASSWORD: local_admin_password
    ports:
      - "127.0.0.1:5050:80"
    volumes:
      - pgadmin_data:/var/lib/pgadmin
    depends_on:
      - postgres

volumes:
  postgres_data:
  pgadmin_data:
```

PostgreSQL and pgAdmin are separate containers on the same Compose network. Named volumes retain database files and pgAdmin settings independently. No auto-restart policy is configured.

The host port is **5433**, mapped to PostgreSQL's container port **5432**. Localhost bindings avoid exposing the services to the network. The passwords and the bootstrap superuser are for local practice only, not production.

```bash
docker compose up -d
docker compose ps
docker compose exec postgres pg_isready -U developer -d learning_db
docker compose exec postgres psql -U developer -d learning_db
```

Inside psql:

```sql
SELECT version();
```

Open pgAdmin at <http://localhost:5050>. Log in with `admin@example.com` / `local_admin_password`, then register a server:

| Field | Value |
|---|---|
| Name | PostgreSQL Learning |
| Host | postgres |
| Port | 5432 |
| Maintenance database | learning_db |
| Username | developer |
| Password | local_dev_password |

From an application running directly on the host:

```env
DATABASE_URL=postgresql://developer:local_dev_password@localhost:5433/learning_db
```

An application on the same Compose network uses `postgres:5432` instead.

| Command | Purpose |
|---|---|
| `docker compose up -d` | Create and start |
| `docker compose stop` | Stop containers |
| `docker compose start` | Start stopped containers |
| `docker compose restart` | Restart containers |
| `docker compose down` | Remove containers/network; retain named volumes |
| `docker compose logs -f postgres` | Follow PostgreSQL logs |
| `docker volume ls` | List volumes |

**Warning:** `docker compose down -v` deletes the declared named volumes and their data. Initialization variables such as `POSTGRES_PASSWORD` only configure a fresh data directory; changing them later does not reset the existing database password.

---

## 3. Databases and schemas

### Create and access a database

Inside psql:

```sql
CREATE DATABASE ecommerce;
```

Skip creation if it already exists. Connect with:

```text
\l
\c ecommerce
```

```sql
SELECT current_database(), current_user;
SELECT datname FROM pg_database;
```

To rename or drop a database, connect to another database first and ensure other sessions are disconnected. The following are reference examples only:

```sql
ALTER DATABASE ecommerce RENAME TO ecommerce_db;
DROP DATABASE ecommerce_db;
```

`DROP DATABASE` permanently removes the database.

### Schema vs table

A **schema** is a logical namespace for database objects; a **table** stores actual data.

```sql
CREATE SCHEMA accounts;

CREATE TABLE accounts.example_users (
    id INTEGER,
    name TEXT,
    age INTEGER
);
```

```sql
SELECT * FROM accounts.example_users;
```

| Concept | Meaning |
|---|---|
| Database | Collection of schemas |
| Schema | Namespace grouping tables, views, functions and other objects |
| Table | Data in rows and columns |
| Column | Named attribute with a data type |
| Row | One record |

The standard default schema is `public`. You do not need to create a custom schema before creating a table.

```sql
SHOW search_path;
SET search_path TO accounts, public;
```

Unqualified names are resolved through the search path. Reset it before the rest of the exercises:

```sql
SET search_path TO public;
```

| Command | Purpose |
|---|---|
| `CREATE SCHEMA inventory;` | Create schema |
| `\dn` | List schemas in psql |
| `\dt accounts.*` | List tables in a schema |
| `ALTER SCHEMA accounts RENAME TO billing;` | Rename |
| `DROP SCHEMA accounts;` | Drop empty schema |
| `DROP SCHEMA accounts CASCADE;` | Drop schema and dependent objects |

Use CASCADE only after reviewing what will be removed.

### Mongoose terminology vs PostgreSQL terminology

| MongoDB / Mongoose | PostgreSQL |
|---|---|
| Database | Database |
| Collection | Table |
| Document | Row |
| Field | Column |
| Mongoose schema (fields, types, validation) | Table definition and constraints |
| No direct equivalent in the usual MongoDB namespace model | PostgreSQL schema |

A Mongoose schema describes document structure. A PostgreSQL schema groups objects. The phrase *table schema* can also mean the structure of a table.

---

## 4. Data types and table creation

### Core data types

| Type | Storage (where fixed) | Typical use |
|---|---|---|
| SMALLINT | 2 bytes | Small integer counts |
| INTEGER / INT | 4 bytes | Quantities, counters |
| BIGINT | 8 bytes | Large integer IDs and counters |
| NUMERIC(p,s) | Variable | Exact decimal values |
| REAL | 4 bytes | Approximate floating-point values |
| DOUBLE PRECISION | 8 bytes | Approximate floating-point values |
| CHAR(n) | Variable | Fixed-length, blank-padded text |
| VARCHAR(n) | Variable | Text with a length restriction |
| TEXT | Variable | Text without a declared length restriction |
| BOOLEAN | 1 byte | TRUE/FALSE |
| DATE | 4 bytes | Calendar date |
| TIME | 8 bytes | Time of day, without time zone |
| TIMESTAMP | 8 bytes | Date/time without time zone |
| TIMESTAMPTZ | 8 bytes | Absolute instant; displayed in session time zone |
| INTERVAL | 16 bytes | Time duration/interval |
| UUID | 16 bytes | Globally unique identifiers |
| JSONB | Variable | Flexible JSON data |
| TEXT[] | Variable | Array of text values |
| BYTEA | Variable | Binary data |

Choose NUMERIC for exact decimal calculations. `NUMERIC(12,2)` has up to 12 total digits, with 2 after the decimal. Use TEXT unless a real length restriction is needed. Use TIMESTAMPTZ for event timestamps and DATE for calendar dates.

### Create the shared practice table

Run in the `ecommerce` database with `public` in the search path:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    age SMALLINT,
    balance NUMERIC(12,2) DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE,
    date_of_birth DATE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

```sql
INSERT INTO users (name, email, age, balance, is_active, date_of_birth)
VALUES
    ('Rahul', 'rahul@example.com', 25, 1500.50, TRUE, '2001-05-15'),
    ('Amit', 'amit@example.com', 28, 300.00, TRUE, '1998-04-10'),
    ('Priya', 'priya@example.com', 24, 0.00, TRUE, '2002-06-01');
```

On a fresh table the generated IDs are 1, 2 and 3, respectively. `created_at` is populated from its default.

```sql
SELECT * FROM users ORDER BY id;
```

```text
\dt
\d users
```

### SQL command categories

| Category | Examples |
|---|---|
| DDL — Data Definition Language | CREATE, ALTER, DROP, TRUNCATE |
| DML — Data Manipulation Language | INSERT, UPDATE, DELETE |
| DQL — Data Query Language | SELECT |
| DCL — Data Control Language | GRANT, REVOKE |
| TCL — Transaction Control Language | BEGIN, COMMIT, ROLLBACK |

These are common teaching categories; terminology varies.

---

## 5. ALTER TABLE and data removal

ALTER TABLE modifies an existing table definition. The examples below are independent exercises; keep the shared table and its original column names for subsequent chapters.

```sql
ALTER TABLE users ADD COLUMN phone VARCHAR(20);
ALTER TABLE users DROP COLUMN phone;
ALTER TABLE users RENAME COLUMN name TO full_name;
ALTER TABLE users RENAME COLUMN full_name TO name;
```

Change a column type (a widening conversion):

```sql
ALTER TABLE users ALTER COLUMN age TYPE INTEGER;
```

For conversions requiring an expression, PostgreSQL supports USING and explicit casts:

```sql
ALTER TABLE users
ALTER COLUMN age TYPE INTEGER USING age::INTEGER;
```

Detailed type casting belongs in advanced SQL.

```sql
ALTER TABLE users ALTER COLUMN balance SET DEFAULT 100;
ALTER TABLE users ALTER COLUMN balance SET DEFAULT 0;
-- To remove a default instead:
-- ALTER TABLE users ALTER COLUMN balance DROP DEFAULT;

ALTER TABLE users RENAME TO customers;
ALTER TABLE customers RENAME TO users;
```

Changing a default does not change existing records. Some ALTER TABLE commands acquire strong locks or rewrite tables; safe production migrations will be covered later.

### DELETE vs TRUNCATE vs DROP

| Command | Removes rows | Removes table definition | Supports WHERE |
|---|---|---|---|
| DELETE | Matching rows, or all if no WHERE | No | Yes |
| TRUNCATE | All | No | No |
| DROP TABLE | All | Yes | No |

**Reference only — do not run these on the shared practice tables if you want to keep their data:**

```sql
DELETE FROM users WHERE id = 1;
TRUNCATE TABLE users;
TRUNCATE TABLE users RESTART IDENTITY;
DROP TABLE users;
```

Foreign keys may prevent truncating or dropping referenced tables. TRUNCATE RESTART IDENTITY resets owned sequences.

---

## 6. CRUD operations

CRUD = Create, Read, Update, Delete.

### INSERT

```sql
INSERT INTO users (name, email, age)
VALUES ('Ravi', 'ravi@example.com', 30);

INSERT INTO users (name, email, age)
VALUES
    ('Raj', 'raj@example.com', 26),
    ('Neha', 'neha@example.com', 29)
RETURNING id, name, email;
```

RETURNING retrieves inserted or modified values without requiring a separate SELECT.

### SELECT

```sql
SELECT * FROM users;
SELECT id, name, email FROM users;
SELECT * FROM users WHERE id = 1;
```

### UPDATE

```sql
UPDATE users SET age = 26 WHERE id = 1;

UPDATE users
SET name = 'Rahul Sharma', age = 27
WHERE id = 1
RETURNING *;

UPDATE users
SET balance = balance + 500
WHERE id = 1;
```

### DELETE

```sql
DELETE FROM users
WHERE email = 'ravi@example.com'
RETURNING *;
```

Without WHERE, UPDATE and DELETE affect every row. Verify the target with SELECT before making destructive changes.

### UPSERT

Handle a conflict on a unique email:

```sql
INSERT INTO users (name, email, age)
VALUES ('Rahul', 'rahul@example.com', 25)
ON CONFLICT (email)
DO UPDATE SET
    name = EXCLUDED.name,
    age = EXCLUDED.age
RETURNING id, name, email;
```

Use `ON CONFLICT (email) DO NOTHING` to ignore an existing email instead.

---

## 7. Filtering, sorting and pagination

### WHERE and logical operators

```sql
SELECT * FROM users WHERE age >= 25;
SELECT * FROM users WHERE age >= 25 AND is_active = TRUE;
SELECT * FROM users WHERE age = 25 OR age = 30;
SELECT * FROM users WHERE NOT is_active;
SELECT * FROM users WHERE id IN (1, 3, 5);
SELECT * FROM users WHERE age BETWEEN 20 AND 30;
```

BETWEEN includes both boundary values. Use parentheses when combining AND and OR if the intended grouping is not obvious.

| Operator | Meaning |
|---|---|
| = | Equal |
| != / <> | Not equal |
| > / >= | Greater than / greater than or equal |
| < / <= | Less than / less than or equal |

### Pattern matching

```sql
SELECT * FROM users WHERE name LIKE 'Ra%';
SELECT * FROM users WHERE name ILIKE '%rahul%';
```

| Pattern | Meaning |
|---|---|
| `Ra%` | Starts with Ra |
| `%ul` | Ends with ul |
| `%ah%` | Contains ah |
| `R_hul` | One unspecified character in place of the underscore |

ILIKE performs case-insensitive pattern matching.

### NULL

```sql
SELECT * FROM users WHERE age IS NULL;
SELECT * FROM users WHERE age IS NOT NULL;
```

NULL represents an unknown or absent value. Do not compare it using `= NULL`.

### Sorting and pagination

```sql
SELECT * FROM users ORDER BY age ASC;
SELECT * FROM users ORDER BY age DESC, id ASC;

SELECT * FROM users
ORDER BY id ASC
LIMIT 10 OFFSET 20;
```

LIMIT returns at most the specified number of rows. OFFSET skips that many rows. Use deterministic sorting with a unique tie-breaker for stable pagination.

```javascript
const offset = (page - 1) * limit;
```

### DISTINCT

```sql
SELECT DISTINCT age FROM users;
```

Returns distinct result values, not distinct entire source records unless all relevant columns are selected.

---

## 8. Constraints and keys

Constraints are rules enforced by the database to prevent invalid data, independently of application-level validation.

### Primary key

A PRIMARY KEY uniquely identifies a row, forbids NULL values and normally creates a unique B-Tree index. A table has one primary key constraint, possibly containing several columns.

```sql
CREATE TABLE user_roles (
    user_id BIGINT,
    role_id BIGINT,
    PRIMARY KEY (user_id, role_id)
);
```

| user_id | role_id | Result |
|---:|---:|---|
| 1 | 10 | Allowed |
| 1 | 20 | Allowed |
| 2 | 10 | Allowed |
| 1 | 10 | Rejected as duplicate |

The combination must be unique, not each column individually.

### Foreign key

A FOREIGN KEY enforces referential integrity between tables.

Create the shared `orders` table:

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY (START WITH 101) PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id),
    amount NUMERIC(12,2) NOT NULL CHECK (amount >= 0),
    status TEXT NOT NULL DEFAULT 'pending'
        CHECK (status IN ('pending', 'completed', 'cancelled'))
);
```

With users 1, 2 and 3 present, insert these sample orders:

```sql
INSERT INTO orders (user_id, amount, status)
VALUES
    (1, 500, 'completed'),
    (1, 800, 'pending'),
    (2, 300, 'completed'),
    (2, 900, 'completed'),
    (3, 200, 'pending');
```

The following is rejected if user 999 does not exist:

```sql
INSERT INTO orders (user_id, amount) VALUES (999, 500);
```

| ON DELETE action | Behavior |
|---|---|
| NO ACTION (default) | Reject if referencing rows remain when checked |
| RESTRICT | Reject without deferring the referential check |
| CASCADE | Delete referencing rows automatically |
| SET NULL | Set referencing column(s) to NULL, if allowed |
| SET DEFAULT | Set referencing columns to valid defaults |

Example column definition:

```sql
user_id BIGINT REFERENCES users(id) ON DELETE CASCADE
```

A foreign key does not automatically index the referencing column. An index is often useful for lookups and parent updates/deletes:

```sql
CREATE INDEX idx_orders_user_id ON orders(user_id);
```

### UNIQUE and NOT NULL

```sql
CREATE TABLE employees (
    id BIGINT PRIMARY KEY,
    email TEXT UNIQUE,
    name TEXT NOT NULL
);
```

| Feature | PRIMARY KEY | UNIQUE |
|---|---|---|
| Prevents duplicate keys | Yes | Yes (subject to NULL behavior) |
| Allows NULL | No | Yes, by default |
| Multiple constraints per table | No | Yes |
| Automatically creates unique index | Yes | Yes |

PostgreSQL normally permits multiple NULLs in a UNIQUE column. PostgreSQL 15+ supports a stricter rule:

```sql
CREATE TABLE unique_email_example (
    email TEXT UNIQUE NULLS NOT DISTINCT
);
```

An empty string is different from NULL.

### CHECK and DEFAULT

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    price NUMERIC(12,2) NOT NULL CHECK (price >= 0),
    quantity INTEGER NOT NULL CHECK (quantity >= 0),
    discount NUMERIC(12,2) DEFAULT 0
        CHECK (discount >= 0 AND discount <= price)
);
```

A CHECK constraint rejects FALSE; it generally allows UNKNOWN (for example, when a nullable value is NULL). Combine it with NOT NULL if a value is mandatory.

DEFAULT supplies a value when a column is omitted or DEFAULT is explicitly used; it is not itself a validation constraint.

### Adding and dropping named constraints

```sql
ALTER TABLE users
ADD CONSTRAINT users_age_check CHECK (age >= 0);

ALTER TABLE users
DROP CONSTRAINT users_age_check;
```

Adding a constraint may fail if existing data violates it.

---

## 9. Table relationships

### One-to-one (1:1)

One user has at most one profile; each profile belongs to one user.

```sql
CREATE TABLE profiles (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id BIGINT UNIQUE NOT NULL REFERENCES users(id),
    bio TEXT,
    address TEXT
);
```

The UNIQUE foreign key prevents multiple profiles for the same user. It does not force every user to have a profile.

### One-to-many (1:N)

One user can have many orders. Each order belongs to one user. The shared orders table implements this with a non-unique foreign key.

```text
users.id (PK) 1 ───────── N orders.user_id (FK)
```

### Many-to-many (N:M)

Students can enroll in many courses, and courses can contain many students. A junction table represents the relationship.

```sql
CREATE TABLE students (
    id BIGINT PRIMARY KEY,
    name TEXT NOT NULL
);

CREATE TABLE courses (
    id BIGINT PRIMARY KEY,
    name TEXT NOT NULL
);

CREATE TABLE enrollments (
    student_id BIGINT REFERENCES students(id),
    course_id BIGINT REFERENCES courses(id),
    PRIMARY KEY (student_id, course_id)
);
```

| Relationship | Implementation |
|---|---|
| One-to-one | Foreign key + UNIQUE |
| One-to-many | Foreign key on the many side |
| Many-to-many | Junction table with two foreign keys |

---

## 10. SQL JOINs

A JOIN combines rows based on a matching condition. It does not require a foreign key, although foreign keys protect relationships.

To illustrate unmatched records, imagine this independent dataset:

**users**

| id | name |
|---:|---|
| 1 | Rahul |
| 2 | Amit |
| 3 | Priya |

**orders**

| id | user_id | amount |
|---:|---:|---:|
| 101 | 1 | 500 |
| 102 | 1 | 800 |
| 103 | 2 | 300 |

The shared practice table has five orders instead, so actual output differs from this illustrative dataset.

### INNER JOIN

```sql
SELECT u.name, o.id AS order_id, o.amount
FROM users u
INNER JOIN orders o ON u.id = o.user_id;
```

| name | order_id | amount |
|---|---:|---:|
| Rahul | 101 | 500 |
| Rahul | 102 | 800 |
| Amit | 103 | 300 |

### LEFT JOIN

```sql
SELECT u.name, o.id AS order_id, o.amount
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;
```

| name | order_id | amount |
|---|---:|---:|
| Rahul | 101 | 500 |
| Rahul | 102 | 800 |
| Amit | 103 | 300 |
| Priya | NULL | NULL |

### RIGHT and FULL OUTER JOIN

```sql
SELECT u.name, o.id AS order_id, o.amount
FROM users u
RIGHT JOIN orders o ON u.id = o.user_id;

SELECT u.name, o.id AS order_id, o.amount
FROM users u
FULL OUTER JOIN orders o ON u.id = o.user_id;
```

RIGHT JOIN preserves all right-side rows; FULL OUTER JOIN preserves unmatched rows on both sides. In the examples, every order references an existing user.

### CROSS JOIN

```sql
SELECT u.name, o.id
FROM users u
CROSS JOIN orders o;
```

Returns every possible combination. With 3 users and 3 orders, the result contains 9 rows.

### SELF JOIN

Join a table to itself using aliases.

```sql
CREATE TABLE staff (
    id BIGINT PRIMARY KEY,
    name TEXT NOT NULL,
    manager_id BIGINT REFERENCES staff(id)
);

SELECT e.name AS employee, m.name AS manager
FROM staff e
LEFT JOIN staff m ON e.manager_id = m.id;
```

| JOIN | Result |
|---|---|
| INNER | Matching rows only |
| LEFT | All left rows plus matches |
| RIGHT | All right rows plus matches |
| FULL OUTER | All rows from both sides |
| CROSS | Every combination |
| SELF | Join within one table |

A condition in WHERE on the right-hand table can remove unmatched rows from a LEFT JOIN. To preserve the left rows while filtering matches, put the condition in ON:

```sql
SELECT u.name, o.id
FROM users u
LEFT JOIN orders o
    ON u.id = o.user_id AND o.status = 'completed';
```

---

## 11. Aggregate functions

Aggregate functions summarize sets of rows. The following examples use the five shared orders created in Section 8.

| id | user_id | amount | status |
|---:|---:|---:|---|
| 101 | 1 | 500 | completed |
| 102 | 1 | 800 | pending |
| 103 | 2 | 300 | completed |
| 104 | 2 | 900 | completed |
| 105 | 3 | 200 | pending |

### Basic aggregates

```sql
SELECT
    COUNT(*) AS total_orders,
    SUM(amount) AS total_amount,
    AVG(amount) AS average_amount,
    MIN(amount) AS minimum_amount,
    MAX(amount) AS maximum_amount
FROM orders;
```

| COUNT | SUM | AVG | MIN | MAX |
|---:|---:|---:|---:|---:|
| 5 | 2700 | 540 | 200 | 900 |

```sql
SELECT COUNT(*), COUNT(amount), COUNT(DISTINCT user_id)
FROM orders;
```

COUNT(*) counts rows; COUNT(column) counts non-NULL values. Most aggregates ignore NULLs. SUM of no rows is NULL, not zero.

### GROUP BY

```sql
SELECT user_id, SUM(amount) AS total_amount
FROM orders
GROUP BY user_id
ORDER BY user_id;
```

| user_id | total_amount |
|---:|---:|
| 1 | 1300 |
| 2 | 1200 |
| 3 | 200 |

```sql
SELECT user_id, status, COUNT(*) AS total_orders
FROM orders
GROUP BY user_id, status;
```

### HAVING

Filters groups after aggregation; WHERE filters rows before grouping.

```sql
SELECT user_id, SUM(amount) AS total_amount
FROM orders
GROUP BY user_id
HAVING SUM(amount) > 1000;
```

Both clauses can be used together:

```sql
SELECT user_id, SUM(amount) AS total_amount
FROM orders
WHERE status = 'completed'
GROUP BY user_id
HAVING SUM(amount) > 1000;
```

### FILTER

Compute multiple conditional aggregates in a single query.

```sql
SELECT
    COUNT(*) AS total_orders,
    COUNT(*) FILTER (WHERE status = 'completed') AS completed_orders,
    COUNT(*) FILTER (WHERE status = 'pending') AS pending_orders
FROM orders;
```

Result: total 5, completed 3, pending 2.

### Logical SQL processing order

```text
FROM / JOIN → WHERE → GROUP BY → HAVING
→ window calculations / SELECT → DISTINCT → ORDER BY → OFFSET / LIMIT
```

This explains SQL semantics, not the physical execution plan chosen by the optimizer.

---

## 12. Subqueries and CTEs

### Subquery

A query inside another query.

```sql
SELECT * FROM orders
WHERE amount > (SELECT AVG(amount) FROM orders);
```

### IN and EXISTS

```sql
SELECT * FROM users
WHERE id IN (
    SELECT user_id FROM orders WHERE status = 'completed'
);
```

EXISTS checks whether a matching row exists.

```sql
SELECT * FROM users u
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.user_id = u.id
);
```

This is correlated because the inner query references an outer query column. To find users without orders:

```sql
SELECT * FROM users u
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.user_id = u.id
);
```

### Common Table Expression (CTE)

A CTE is a named result that can be referenced within one SQL statement.

```sql
WITH user_totals AS (
    SELECT user_id, SUM(amount) AS total
    FROM orders
    GROUP BY user_id
)
SELECT * FROM user_totals
WHERE total > 1000;
```

Multiple CTEs can break complex queries into readable stages:

```sql
WITH completed_orders AS (
    SELECT * FROM orders WHERE status = 'completed'
),
user_totals AS (
    SELECT user_id, SUM(amount) AS total
    FROM completed_orders
    GROUP BY user_id
)
SELECT u.name, t.total
FROM user_totals t
JOIN users u ON u.id = t.user_id;
```

| Subquery | CTE |
|---|---|
| Nested SQL query | Named query with WITH |
| Useful for compact expressions | Useful for multi-stage queries |
| Usually scoped to its containing expression or query | Can be reused within the statement |
| Does not create a permanent table | Does not create a permanent table |

A CTE is not automatically faster. Recursive CTEs, inlining and materialization will be covered during advanced query practice.

---

## 13. Window functions

Window functions calculate values over related rows while preserving the original rows.

### GROUP BY vs window functions

```sql
SELECT user_id, SUM(amount) AS total
FROM orders GROUP BY user_id;
```

This returns one row per user.

```sql
SELECT id, user_id, amount,
       SUM(amount) OVER (PARTITION BY user_id) AS total
FROM orders
ORDER BY id;
```

| id | user_id | amount | total |
|---:|---:|---:|---:|
| 101 | 1 | 500 | 1300 |
| 102 | 1 | 800 | 1300 |
| 103 | 2 | 300 | 1200 |
| 104 | 2 | 900 | 1200 |
| 105 | 3 | 200 | 200 |

- OVER defines the function's window.
- PARTITION BY divides the result into separate groups.
- ORDER BY within OVER defines the sequence of rows in each partition.

### ROW_NUMBER

```sql
SELECT id, user_id, amount,
       ROW_NUMBER() OVER (
           PARTITION BY user_id ORDER BY amount DESC, id
       ) AS row_num
FROM orders;
```

Useful for top-N results or the latest record per category.

### Ranking

```sql
SELECT id, amount,
       ROW_NUMBER() OVER (ORDER BY amount DESC, id) AS row_num,
       RANK() OVER (ORDER BY amount DESC) AS rank,
       DENSE_RANK() OVER (ORDER BY amount DESC) AS dense_rank
FROM orders;
```

| Score | ROW_NUMBER | RANK | DENSE_RANK |
|---:|---:|---:|---:|
| 100 | 1 | 1 | 1 |
| 90 | 2 | 2 | 2 |
| 90 | 3 | 2 | 2 |
| 80 | 4 | 4 | 3 |

ROW_NUMBER always allocates distinct sequential numbers; RANK has gaps after ties, DENSE_RANK does not.

### LAG and LEAD

```sql
SELECT id, amount,
       LAG(amount) OVER (ORDER BY id) AS previous_amount,
       LEAD(amount) OVER (ORDER BY id) AS next_amount
FROM orders
ORDER BY id;
```

| id | amount | previous_amount | next_amount |
|---:|---:|---:|---:|
| 101 | 500 | NULL | 800 |
| 102 | 800 | 500 | 300 |
| 103 | 300 | 800 | 900 |
| 104 | 900 | 300 | 200 |
| 105 | 200 | 900 | NULL |

### Running total

```sql
SELECT id, amount,
       SUM(amount) OVER (
           ORDER BY id ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_total
FROM orders
ORDER BY id;
```

| id | running_total |
|---:|---:|
| 101 | 500 |
| 102 | 1300 |
| 103 | 1600 |
| 104 | 2500 |
| 105 | 2700 |

Window ordering does not guarantee final output order; use an outer ORDER BY. Window frames will be covered in depth later.

---

## 14. Views and materialized views

### Regular view

A view is a saved query that behaves like a virtual table. It does not store a separate result.

```sql
CREATE VIEW user_orders AS
SELECT u.name, o.id AS order_id, o.amount
FROM users u
JOIN orders o ON u.id = o.user_id;

SELECT * FROM user_orders;
```

Useful for simplifying queries, creating a stable reporting interface and exposing a limited set of columns with appropriate permissions.

### Materialized view

Physically stores the result of a query.

```sql
CREATE MATERIALIZED VIEW user_order_summary AS
SELECT
    user_id,
    COUNT(*) AS total_orders,
    SUM(amount) AS total_amount
FROM orders
GROUP BY user_id;

SELECT * FROM user_order_summary;
```

The materialized view does not automatically change when underlying tables change.

```sql
REFRESH MATERIALIZED VIEW user_order_summary;
```

Create a qualifying unique index to enable concurrent refresh on an already populated materialized view:

```sql
CREATE UNIQUE INDEX idx_summary_user
ON user_order_summary(user_id);

REFRESH MATERIALIZED VIEW CONCURRENTLY user_order_summary;
```

Concurrent refresh allows reads during refresh and has additional requirements and costs.

| Feature | View | Materialized view |
|---|---|---|
| Stores query definition | Yes | Yes |
| Stores result rows | No | Yes |
| Freshness | Current query snapshot | Last refresh |
| Direct indexes | No | Yes |
| Extra data storage | No | Yes |
| Refresh required | No | Yes |

Use a regular view for reusable fresh queries. Consider a materialized view for repeated expensive queries where stale results are acceptable.

### Manage views

```sql
CREATE OR REPLACE VIEW user_orders AS
SELECT u.name, o.id AS order_id, o.amount
FROM users u
JOIN orders o ON u.id = o.user_id
WHERE o.status = 'completed';
```

CREATE OR REPLACE must preserve existing output column names, order and types (new columns may be added at the end).

Reference only:

```sql
DROP VIEW user_orders;
DROP MATERIALIZED VIEW user_order_summary;
```

---

## 15. JSON, JSONB and arrays

### JSON vs JSONB

| Feature | JSON | JSONB |
|---|---|---|
| Representation | Original JSON text | Decomposed binary representation |
| Insert overhead | Usually lower | Usually higher |
| Repeated query processing | Usually slower | Usually faster |
| Direct GIN indexing | No | Yes |
| Preserves object key order | Yes | No |
| Duplicate object keys | Preserved | Last value retained |

Prefer JSONB for queryable flexible metadata in typical applications.

### Create and insert JSONB

```sql
CREATE TABLE devices (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    metadata JSONB
);

INSERT INTO devices (name, metadata)
VALUES (
    'Laptop',
    '{
        "brand": "Dell",
        "ram": 16,
        "storage": 512,
        "processor": {
            "model": "Intel i7",
            "cores": 8
        }
    }'
);
```

### Access and filter JSONB

```sql
SELECT metadata->'brand' FROM devices;
SELECT metadata->>'brand' FROM devices;
SELECT metadata->'processor'->>'model' FROM devices;
```

`->` returns JSONB for a JSONB input; `->>` returns text.

```sql
SELECT * FROM devices WHERE metadata->>'brand' = 'Dell';
SELECT * FROM devices WHERE metadata @> '{"ram": 16}';
SELECT * FROM devices WHERE metadata ? 'processor';
```

| Operator | Purpose |
|---|---|
| `->` | Extract JSON value |
| `->>` | Extract as text |
| `@>` | JSONB containment |
| `?` | Top-level key or string-element existence |
| `-` | Remove a key or specified element |
| `\|\|` | Concatenate JSONB values (object merge is shallow) |

### Update JSONB

```sql
UPDATE devices
SET metadata = jsonb_set(metadata, '{ram}', '32')
WHERE id = 1;

UPDATE devices
SET metadata = metadata || '{"color": "black"}'
WHERE id = 1;

UPDATE devices
SET metadata = metadata - 'color'
WHERE id = 1;
```

### Native arrays

```sql
CREATE TABLE articles (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title TEXT,
    tags TEXT[]
);

INSERT INTO articles (title, tags)
VALUES (
    'Introduction to PostgreSQL',
    ARRAY['database', 'sql', 'backend']
);
```

```sql
SELECT tags[1] FROM articles;
SELECT * FROM articles WHERE 'sql' = ANY(tags);

UPDATE articles
SET tags = array_append(tags, 'postgresql')
WHERE id = 1;
```

PostgreSQL arrays are one-based by default.

### Choose the right model

| Requirement | Recommended representation |
|---|---|
| Predictable and validated fields | Traditional typed columns |
| Flexible, optional metadata | JSONB |
| JSON payloads needing queries | JSONB |
| Preserve original JSON formatting | JSON or text, depending on need |
| Small collections of simple values | Array |
| Independent entities and relationships | Separate tables and foreign keys |

Avoid storing everything in JSONB. Relational columns provide clearer types, constraints and relationships.

---

## 16. Quick reference and practice

### psql essentials

| Command | Purpose |
|---|---|
| `\l` | List databases |
| `\c ecommerce` | Connect to database |
| `\dn` | List schemas |
| `\dt` | List visible tables |
| `\dt public.*` | List tables in specific schema |
| `\d users` | Describe table |
| `\dv` | List views |
| `\dm` | List materialized views |
| `\di` | List indexes |
| `\du` | List roles |
| `\x` | Toggle expanded display |
| `\timing` | Toggle query timing |
| `\q` | Exit psql |

### SQL essentials

| Task | SQL |
|---|---|
| Create database | `CREATE DATABASE ecommerce;` |
| Create schema | `CREATE SCHEMA inventory;` |
| Create table | `CREATE TABLE ...;` |
| Modify structure | `ALTER TABLE ...;` |
| Insert | `INSERT INTO ... VALUES ...;` |
| Read | `SELECT ... FROM ...;` |
| Update | `UPDATE ... SET ... WHERE ...;` |
| Delete rows | `DELETE FROM ... WHERE ...;` |
| Return affected rows | `RETURNING ...` |
| Upsert | `ON CONFLICT ... DO UPDATE ...` |
| Filter | `WHERE` |
| Sort | `ORDER BY` |
| Paginate | `LIMIT ... OFFSET ...` |
| Group | `GROUP BY` |
| Filter groups | `HAVING` |
| Join | `JOIN ... ON ...` |
| Named query result | `WITH ... AS (...)` |
| Window calculation | `... OVER (...)` |
| Virtual table | `CREATE VIEW ...` |
| Stored query result | `CREATE MATERIALIZED VIEW ...` |
| Refresh stored result | `REFRESH MATERIALIZED VIEW ...` |

### Practice checklist

Using the shared users and orders tables:

- [ ] Create and connect to the practice database from psql and pgAdmin.
- [ ] Create the users and orders tables with appropriate data types.
- [ ] Insert records and retrieve a result with RETURNING.
- [ ] Filter users by age, sort them, and paginate with a stable order.
- [ ] Attempt an invalid foreign key or negative amount; observe the rejection.
- [ ] Join users and completed orders while retaining users without completed orders.
- [ ] Calculate order counts and total amounts per user with GROUP BY.
- [ ] Filter aggregated totals using HAVING.
- [ ] Rewrite a multi-stage query using WITH.
- [ ] Calculate a running total with a window function.
- [ ] Create and refresh a materialized view.
- [ ] Insert, query and modify JSONB metadata.
- [ ] Insert and search an array.

### Reference documentation

- [PostgreSQL 17 documentation](https://www.postgresql.org/docs/17/)
- [PostgreSQL SQL language](https://www.postgresql.org/docs/17/sql.html)
- [psql reference](https://www.postgresql.org/docs/17/app-psql.html)
- [PostgreSQL Docker image](https://hub.docker.com/_/postgres)
- [pgAdmin documentation](https://www.pgadmin.org/docs/pgadmin4/latest/)

---

**Next phase: Node.js integration with the native PostgreSQL driver (`pg`), parameterized queries, connection pools, then Prisma and migrations.**
