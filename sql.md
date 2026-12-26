## sql Database
PostgreSQL Mastery Roadmap
Phase 1 — PostgreSQL Fundamentals
- What PostgreSQL is and why it exists
- Database architecture: server, cluster, database, schema, table
- PostgreSQL processes and connection lifecycle
- How PostgreSQL stores data: pages, tuples and heap storage
- Roles, users and permissions
- Essential psql commands
Phase 2 — SQL Mastery
- DDL, DML, DQL, DCL and TCL
- PostgreSQL data types
- Primary keys, foreign keys and constraints
- Joins and subqueries
- Aggregations and grouping
- CTEs and recursive CTEs
- Window functions
- Views and materialized views
- RETURNING and ON CONFLICT
- JSONB and arrays
Phase 3 — Database Design
- Entity relationships
- Normalization and denormalization
- Natural vs surrogate keys
- BIGINT vs UUID
- Financial data modelling
- Multi-tenant database architecture
- Soft deletes and audit tables
- Database migrations and schema evolution
Practical: Design a multi-tenant payment management system.
Phase 4 — Transactions & Concurrency
One of the most important phases for senior developers.
- ACID properties
- MVCC internals
- Transaction isolation levels
- Dirty reads, non-repeatable reads and phantom reads
- Race conditions
- Lost updates
- Row-level and table-level locking
- SELECT FOR UPDATE
- NOWAIT and SKIP LOCKED
- Optimistic and pessimistic locking
- Deadlocks
- Advisory locks
- Savepoints
Practical: Prevent double withdrawals from a wallet under concurrent requests.
Phase 5 — Indexing
- How indexes work internally
- B-Tree indexes
- Hash indexes
- Composite indexes
- Partial indexes
- Unique indexes
- Expression indexes
- Covering indexes
- GIN, GiST and BRIN indexes
- Index selectivity
- Index scans vs sequential scans
- Index maintenance and overhead
Practical: Optimize queries on a transaction table containing 10 million records.
Phase 6 — Query Performance
- Query execution lifecycle
- Query planner and optimizer
- EXPLAIN
- EXPLAIN ANALYZE
- Buffer statistics
- Nested Loop, Hash Join and Merge Join
- Cardinality estimation
- Query execution cost
- N+1 query problem
- Offset vs cursor pagination
- pg_stat_statements
- Slow query investigation
Phase 7 — PostgreSQL Internals
- Shared buffers
- WAL (Write-Ahead Logging)
- Checkpoints
- Transaction IDs
- Dead tuples
- VACUUM and Autovacuum
- ANALYZE
- Table and index bloat
- Transaction ID wraparound
- TOAST storage
- Crash recovery
Phase 8 — Node.js Integration
- node-postgres (pg)
- Connection pools
- Connection leaks
- Prepared statements
- Parameterized queries
- Transaction management
- Prisma and raw SQL
- Bulk inserts and COPY
- Statement and transaction timeouts
- PgBouncer
- Graceful shutdown
Phase 9 — Scaling & High Availability
- Vertical and horizontal scaling
- Declarative table partitioning
- Range, list and hash partitioning
- Read replicas
- Physical replication
- Logical replication
- Synchronous and asynchronous replication
- Replication lag
- Failover
- Change Data Capture (CDC)
- Sharding
- PostgreSQL with Redis and Kafka
Phase 10 — Security, Backup & Production
- SQL injection prevention
- Role-based access control
- Row-level security (RLS)
- SSL/TLS
- pg_hba.conf
- Database auditing
- pg_dump and pg_restore
- Point-in-time recovery (PITR)
- Zero-downtime migrations
- Monitoring and alerting
- AWS RDS PostgreSQL
- Production incident investigation


Phase 1 — PostgreSQL Fundamentals
1.1 What is PostgreSQL?
PostgreSQL is an open-source, object-relational database management system (ORDBMS).
Object-Relational Database Management System (ORDBMS) means a relational database with additional object-like capabilities.
1. Relational

Data is stored in tables, rows and columns. Tables are related through keys.
This is traditional relational database functionality.
```sql
CREATE TYPE address AS (
    city TEXT,
    country TEXT,
    pincode TEXT
);
```
```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);
```

Now you can use that custom type as a table column.
```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name TEXT,
    home_address address
);
```

```sql
INSERT INTO users
VALUES (1, 'Suraj', ROW('Dubai', 'UAE', '00000'));

SELECT (home_address).city FROM users;
```


ORDBMS = Relational database capabilities + object-oriented features and extensibility.
Object

It doesn't mean PostgreSQL stores JavaScript objects directly or behaves like MongoDB.
PostgreSQL allows you to define your own complex data types, similar to defining structures in programming languages.

Its responsibilities are:
- Store and retrieve structured data.
- Maintain data integrity using constraints.
- Execute SQL queries efficiently.
- Handle multiple concurrent connections.
- Manage transactions safely.
- Ensure data durability and recovery after crashes.
Why PostgreSQL?
Suppose you're developing a payment backend where thousands of users are performing transactions simultaneously.

PostgreSQL provides:
Capability	Purpose
ACID	Reliable transactions
MVCC	Concurrent data access
Constraints	Prevent invalid data
Indexing	Faster data retrieval
WAL	Durability and crash recovery
Replication	High availability
JSONB	Flexible document storage


1. Cluster
A collection of databases managed by a PostgreSQL server instance.

A cluster can contain multiple databases and shares resources such as configuration, roles and WAL.

Note: A PostgreSQL cluster does not necessarily mean multiple machines.


2. Database
An isolated collection of schemas and database objects.
```sql
CREATE DATABASE ecommerce;
```
A PostgreSQL connection is established to a specific database.

3. Schema
A logical namespace inside a database used to organize objects.
```sql
CREATE SCHEMA sales;
CREATE SCHEMA inventory;
```
PostgreSQL creates a schema named public by default.

4. Table
Stores data in rows and columns.
```sql
CREATE TABLE sales.orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    amount NUMERIC(12,2)
);
```


PostgreSQL creates a schema named public by default.

1.1 Create and Access a Database
Connect to PostgreSQL using terminal
```bash
psql -U postgres -h localhost -p 5432
```

psql is PostgreSQL's command-line client.

Create a database
```sql
CREATE DATABASE learning_db;
```
List databases
`\l`
Connect to a database
```sql
\c learning_db
```

Check if PostgreSQL is already installed
```bash
psql --version
sudo systemctl status postgresql
pg_lsclusters

// Install PostgreSQL
sudo apt update
sudo apt install postgresql postgresql-contrib -y
sudo systemctl enable --now postgresql
pg_isready
// Expected output:
</var/run/postgresql:5432 - accepting connections
```
4. Open the interactive SQL terminal
```bash
sudo -u postgres psql
SELECT version();
```

5. Create a dedicated learning user and database
```sql
CREATE USER developer;
\password developer
CREATE DATABASE learning_db OWNER developer;
```
Enter a strong password when prompted.
`\q`
`psql -h localhost -p 5432 -U developer -d learning_db`


Docker Compose
No need to install PostgreSQL or pgAdmin directly on Ubuntu. We can start and stop everything whenever required, while keeping our data persistent.

1. Create a directory
```bash
mkdir -p ~/postgres-learning
cd ~/postgres-learning
nano compose.yaml
```
Docker Compose configuration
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
I'm using PostgreSQL 17, a separate host port 5433 to avoid conflicts with native installations, and localhost-only access. The example passwords are for local learning, not production.

3. Start everything
```bash
docker compose up -d
docker compose ps
docker compose exec postgres psql -U developer -d learning_db
```
Now you can directly execute SQL:
```sql
SELECT version();
```
Exit with \q.

6. Connect from an external local application
```env
DATABASE_URL=postgresql://developer:local_dev_password@localhost:5433/learning_db
```
Start and stop whenever needed
Command	                               Behaviour
docker compose up -d	              Create and start
docker compose stop	                Stop containers
docker compose start	              Start stopped containers
docker compose restart	            Restart containers
docker compose down	                Remove containers, retain named volumes
docker compose logs -f postgres	    View PostgreSQL logs
docker volume ls	                  List Docker volumes

Never execute docker compose down -v unless you intentionally want to delete the stored database data and pgAdmin settings

Database Creation

Schemas in PostgreSQL

A schema is a logical namespace inside a database that organizes database objects, such as tables, views, functions and sequences.

Why do we need schemas?
- Organize related tables.
- Avoid table name conflicts.
- Manage permissions separately.
- Logically separate different modules within a database.

A schema organizes tables. A table stores actual data.

ecommerce — Database
accounts — Schema
users — Table
id	  name	   age
1	    Rahul	   25
2	     Amit	   28

roles — Table
id	role
1	admin
2	customer

Schema
A container that logically groups database objects.
`CREATE SCHEMA accounts;`
Table
A structure that stores actual records in rows and columns.
```sql
CREATE TABLE accounts.users (
    id INT,
    name TEXT,
    age INT
);
```
Key differences
Feature	Schema	Table
Stores actual records	No	Yes
Contains columns	No	Yes
Contains tables	Yes	No
Purpose	Organization	Data storage
Mandatory to create manually	No	Yes, to store relational records


My understanding comes from Mongoose, where the word schema has a different meaning.
Remember this mapping
Mongoose / MongoDB	PostgreSQL
Database	Database
Collection	Table
Document	Row
Field	Column
Mongoose schema	Table definition
No direct equivalent	PostgreSQL schema


Create a Database and Table
```mysql
CREATE DATABASE ecommerce;
// Connect to it:
\c ecommerc

```
PostgreSQL data types


Numeric types
Data type	                               Size	        Usage
SMALLINT	                              2 bytes	    Small integers, age
INTEGER	                                4 bytes	    Counts, quantities
BIGINT	                                8 bytes	    Large IDs, counters
NUMERIC(p,s)	                          Variable	  Exact decimal values, money
REAL	                                  4 bytes	    Approximate decimal values
DOUBLE PRECISION	                      8 bytes	    Scientific calculations

String types
  Data type	         Usage
  CHAR(n)	           Fixed-length characters
VARCHAR(n)	         Variable-length text with length limit
   TEXT	               Variable-length text without a declared length limit

   
Date and time types
Data type	         Example
DATE	             2026-12-27
TIME	             10:30:00
TIMESTAMP	         Date and time without time zone
TIMESTAMPTZ	       Timestamp representing an absolute instant
INTERVAL	         2 days

Other important types
Data type	             Example
BOOLEAN	               true, false
UUID	                 Universally unique identifier
JSONB	                 Structured JSON data
TEXT[]	               Array of strings
BYTEA	                 Binary data

Create a users table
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
Insert data
```sql
INSERT INTO users (
    name,
    email,
    age,
    balance,
    is_active,
    date_of_birth
)
VALUES (
    'Rahul',
    'rahul@example.com',
    25,
    1500.50,
    TRUE,
    '2001-05-15'
);

```
id and created_at are generated automatically.


Inspect the table structure
```sql
\d users
```
List all visible tables:
```sql
\dt
```
1.4 ALTER TABLE
ALTER TABLE is used to modify the structure of an existing table without deleting the table itself.
1. Add a column
 ```sql
 ALTER TABLE users
ADD COLUMN phone VARCHAR(20);
 ```
Remove a column
```sql
ALTER TABLE users
DROP COLUMN phone;
```
Rename a column
```sql
ALTER TABLE users
RENAME COLUMN name TO full_name;
```
When PostgreSQL cannot automatically convert the existing data, use USING:
```sql
ALTER TABLE users
ALTER COLUMN age TYPE INTEGER
USING age::INTEGER;
```

1.4 ALTER TABLE
ALTER TABLE is used to modify the structure of an existing table without deleting the table itself.t meaning.Create a Database and Table


Set or remove a default value
```sql
ALTER TABLE users
ALTER COLUMN balance SET DEFAULT 100;
```
Remove the default:
```sql
ALTER TABLE users
ALTER COLUMN balance DROP DEFAULT;
```
Rename a table
```sql
ALTER TABLE users
RENAME TO customers;
```

TRUNCATE vs DROP vs DELETE
These are three important commands to understand.
Command	 Removes records	 Removes table structure	 Supports WHERE
DELETE	      Yes	                No	                   Yes
TRUNCATE	     All	              No	                    No
DROP	         All	              Yes	                    No


```sql
DELETE FROM users WHERE id = 1;
TRUNCATE TABLE users;
DROP TABLE users;
```


CRUD Operations
CRUD stands for:
Operation	           SQL command
Create	                INSERT
Read	                  SELECT
Update	                UPDATE
Delete	                 DELETE

1. INSERT
Insert a single record:
```sql
INSERT INTO users (name, email, age)
VALUES ('Rahul', 'rahul@example.com', 25);

```
Insert multiple records:
```sql
INSERT INTO users (name, email, age)
VALUES
    ('Amit', 'amit@example.com', 28),
    ('Priya', 'priya@example.com', 24),
    ('Ravi', 'ravi@example.com', 30);
```
Insert and return the newly created record:
```sql
 INSERT INTO users (name, email, age)
VALUES ('Raj', 'raj@example.com', 26)
RETURNING *;
```
RETURNING is particularly useful in backend APIs because you can retrieve the inserted record without executing another query.

SELECT
Retrieve all records:

```sql
 SELECT * FROM users;
SELECT id, name, email FROM users;
 
```

3. UPDATE
Update a single column:
```sql
UPDATE users
SET age = 26
WHERE id = 1;

// Update multiple columns:
UPDATE users
SET name = 'Rahul Sharma',
    age = 27
WHERE id = 1
RETURNING *;

Increment an existing value:

UPDATE users
SET balance = balance + 500
WHERE id = 1;
```

4. DELETE
Delete a specific record:
```sql
DELETE FROM users
WHERE id = 1;
//Delete and return the deleted record:
DELETE FROM users
WHERE id = 2
RETURNING *;

Important: Always check your WHERE condition before executing UPDATE or DELETE. Without it, the operation affects every row in the table.

1.6 Filtering, Sorting and Pagination
1. WHERE — Filter records
``` 
```sql
SELECT * FROM users WHERE age >= 25;
```
Comparison operators
Operator	   Meaning
=	             Equal
!= or <>	    Not equal
>	            Greater than
<	            Less than
>=	          Greater than or equal
<=	          Less than or equal


. AND, OR, NOT

```sql
SELECT * FROM users
WHERE age >= 25 AND is_active = TRUE;

SELECT * FROM users
WHERE age = 25 OR age = 30;

SELECT * FROM users
WHERE NOT is_active;
```

IN — Match multiple values
```sql
SELECT * FROM users
WHERE id IN (1, 3, 5);
```
BETWEEN — Match a range
```sql
SELECT * FROM users
WHERE age BETWEEN 20 AND 30;
```

LIKE and ILIKE — Search text
```sql
SELECT * FROM users
WHERE name LIKE 'Ra%';


```

Pattern	    Meaning
'Ra%'	    Starts with Ra
'%ul'	    Ends with ul
'%ah%'	  Contains ah
'R_hul'	  One unspecified character
PostgreSQL also supports ILIKE for case-insensitive searching.
SELECT * FROM users
WHERE name ILIKE '%rahul%';

NULL — Check missing values
```sql
SELECT * FROM users
WHERE age IS NULL;

SELECT * FROM users
WHERE age IS NOT NULL;

```
Never use age = NULL to check missing values.

ORDER BY — Sorting
```sql
// Ascending:
SELECT * FROM users ORDER BY age ASC;
//Descending:
SELECT * FROM users ORDER BY age DESC;
```
Sort by multiple columns:
```sql
SELECT * FROM users
ORDER BY age DESC, id ASC;
```
. LIMIT and OFFSET — Pagination
```sql
SELECT * FROM users
ORDER BY id ASC
LIMIT 10 OFFSET 20;
```

- LIMIT 10 — Return a maximum of 10 records.
- OFFSET 20 — Skip the first 20 records.
const offset = (page - 1) * limit;

9. DISTINCT — Remove duplicate results
```sql
SELECT DISTINCT age FROM users;
```

1.7 Constraints and Keys

Constraints are rules enforced by the database to prevent invalid data from being stored.
Even if application-level validation fails, PostgreSQL can reject invalid records.\
1. primary key
``` sql
  CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name TEXT
);
   ```
A primary key guarantees:
- Unique values.
- No NULL values.
- Automatically creates a unique B-Tree index.
A table can have only one primary key constraint, but that key can contain multiple columns.


Composite primary key
```sql
CREATE TABLE user_roles (
    user_id BIGINT,
    role_id BIGINT,
    PRIMARY KEY (user_id, role_id)
);
```
user_id	role_id	Result
1	10	Allowed
1	20	Allowed
2	10	Allowed
1	10	Rejected

The combination must be unique, not each individual column.

2. FOREIGN KEY
Maintains relationships and referential integrity between tables.

users
id (PK)	  name
1	        Rahul
2	        Amit
orders.user_id references users.id
orders
id (PK)	    user_id (FK)	amount
 101	        1	            500
102	          1	            800
103	          2	            300


```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id BIGINT REFERENCES users(id),
    amount NUMERIC(12,2)
);
```
When inserting an order:

```sql
INSERT INTO orders (user_id, amount)
VALUES (999, 500);
```

PostgreSQL rejects this if user 999 does not exist.

Action	           Behaviour
NO ACTION         Reject deletion if references remain; default
RESTRICT	        Reject deletion immediately
CASCADE	          Automatically delete dependent records
SET NULL	        Set foreign key values to NULL
SET DEFAULT	      Set foreign key values to their default


```sql
user_id BIGINT REFERENCES users(id)
ON DELETE CASCADE
```

: PostgreSQL does not automatically create an index on the referencing foreign key column.
You may need to create one explicitly for performance.
```sql
CREATE INDEX idx_orders_user_id
ON orders(user_id);
```
3. UNIQUE
Prevents duplicate values.

```sql
CREATE TABLE employees (
    id BIGINT PRIMARY KEY,
    email TEXT UNIQUE
);
```

A table can have multiple unique constraints.

PRIMARY KEY vs UNIQUE
Feature	               PRIMARY KEY	UNIQUE
Prevents duplicates	          Yes	   Yes
Allows NULL	                   No	   Yes, by default
Multiple per table	            No	 Yes
Automatically creates index	   Yes	 Yes

PostgreSQL normally allows multiple NULL values in a unique column. To treat nulls as equal, PostgreSQL 15+ supports:
```sql
email TEXT UNIQUE NULLS NOT DISTINCT
```
NOT NULL
Ensures a column cannot contain a missing value.
```sql
name TEXT NOT NULL
```

Remember, an empty string '' is not the same as NULL.


5. CHECK
Enforces a condition on stored values.
```sql
CREATE TABLE products (
    id BIGINT PRIMARY KEY,
    price NUMERIC(12,2) NOT NULL CHECK (price >= 0),
    quantity INTEGER NOT NULL CHECK (quantity >= 0)
);
```
This prevents negative prices and quantities.

DEFAULT
Provides a value when a column is omitted from an INSERT.
```sql
balance NUMERIC(12,2) DEFAULT 0
created_at TIMESTAMPTZ DEFAULT NOW()
```
DEFAULT does not prevent invalid values. It only supplies a value when one is not specified.

Adding constraints to existing tables
```sql
ALTER TABLE users
ADD CONSTRAINT unique_user_email UNIQUE (email);
```
Remove a named constraint:
```sql
ALTER TABLE users
DROP CONSTRAINT unique_user_email;
```

Rule	              Responsibility
PRIMARY KEY	       Identify a record
FOREIGN KEY	       Maintain relationships
UNIQUE	           Prevent duplicates
NOT NULL	         Require a value
CHECK	             Enforce a condition
DEFAULT	           Supply a default value

Don't rely entirely on backend validation for data integrity. Enforce critical rules at the database level as well.
