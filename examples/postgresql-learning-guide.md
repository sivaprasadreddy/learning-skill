# PostgreSQL Learning Guide

> **Version targeted**: PostgreSQL 17 (released 2024). Notes are flagged where behavior changed significantly from Postgres 14 or earlier.
> **Assumes**: You've used a relational database at least once — even SQLite or MySQL counts. If SQL is completely new to you, budget an extra week on Basics.
> **Scope note**: This guide covers PostgreSQL as a database — data modeling, querying, indexing, and operations. Application-level ORM usage (SQLAlchemy, Hibernate, Prisma) deserves its own guide; we touch on raw drivers here to keep you grounded in what's actually happening.

---

## Section 1 — Overview & Concept Map

PostgreSQL is a battle-hardened, open-source relational database that has been in active development since 1996. It stands apart from MySQL/MariaDB with its strict SQL standard compliance, rich type system (arrays, JSONB, ranges, custom types), powerful indexing options, and a reputation for correctness first. In 2025 it is the default database choice for most new projects — it's what you should reach for unless you have a specific reason not to.

### Concept Map

#### 🟢 Basics

| Concept | Summary |
|---|---|
| Data Model & psql CLI | How relational databases organize data into tables, rows, and columns; navigating Postgres with the `psql` client |
| Data Types | Postgres's rich type system: numeric, text, boolean, date/time, UUID, arrays, JSONB |
| CRUD | `SELECT`, `INSERT`, `UPDATE`, `DELETE` — the four operations every query is built from |
| Filtering & Sorting | `WHERE`, `ORDER BY`, `LIMIT`, `OFFSET`, operators, pattern matching (`LIKE`, `ILIKE`) |
| NULL Semantics | How NULL behaves in comparisons, aggregations, and boolean logic — this surprises almost everyone |
| Constraints | `PRIMARY KEY`, `UNIQUE`, `NOT NULL`, `CHECK`, `FOREIGN KEY` — enforcing data integrity at the database level |

#### 🔵 Foundational

| Concept | Summary |
|---|---|
| Joins | `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `FULL OUTER JOIN`, `CROSS JOIN` — combining data from multiple tables |
| Aggregations & Grouping | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` with `GROUP BY` and `HAVING` |
| Schema Design & Normalization | Designing tables to eliminate redundancy; 1NF, 2NF, 3NF; when to denormalize |
| Indexes | B-tree indexes, partial indexes, expression indexes; reading `EXPLAIN` output to know when they're used |
| Transactions & ACID | `BEGIN`, `COMMIT`, `ROLLBACK`; isolation levels; what happens when two transactions collide |
| Migrations | Evolving schema safely over time with versioned migration scripts (Flyway, Liquibase, or manual) |
| Subqueries & CTEs | Scalar subqueries, `IN`/`EXISTS`, Common Table Expressions (`WITH`) — building readable multi-step queries |

#### 🔴 Advanced

| Concept | Summary |
|---|---|
| Query Optimization & EXPLAIN ANALYZE | Reading query plans, identifying seq scans that should be index scans, rewriting slow queries |
| Window Functions | `ROW_NUMBER`, `RANK`, `LAG`, `LEAD`, `SUM OVER` — analytics without collapsing rows |
| JSONB & Advanced Types | Storing, querying, and indexing semi-structured data; arrays, range types, `pg_trgm` |
| Partitioning | Splitting large tables into child partitions by range, list, or hash for manageability and performance |
| Replication & High Availability | Streaming replication, logical replication, standby servers, failover strategies |
| Connection Pooling (PgBouncer) | Why naive connection handling kills Postgres under load; how a pooler fixes it |
| Vacuuming & Bloat | How MVCC creates dead tuples, why `VACUUM` matters, autovacuum tuning, table bloat |

---

## Section 2 — Weekly Learning Schedule

> Assumes 1–2 hours/day, 5 days/week.

### Week 1: The Postgres Mental Model

This week you'll go from zero to comfortable — connecting, exploring, and writing your first real queries. Focus on building intuition, not memorizing syntax.

- **Day 1**: Install Postgres locally (see Section 3). Connect with `psql`. Run `\l`, `\dt`, `\d tablename`. Create a database and your first table. Insert rows.
- **Day 2**: Learn the Postgres type system — pick 3 numeric types, 2 text types, date/time, boolean, UUID. Create a table that uses 6+ different types.
- **Day 3**: Write `SELECT` queries with `WHERE`, comparison operators, `AND`/`OR`/`NOT`, `BETWEEN`, `IN`, `LIKE`, `ILIKE`. Load the pagila sample database (see Section 3) and explore it.
- **Day 4**: Learn `ORDER BY` (with `ASC`/`DESC`, `NULLS FIRST`/`NULLS LAST`), `LIMIT`, `OFFSET`. Write pagination queries.
- **Day 5**: Spend the full session with NULL. Write queries where NULL appears in `WHERE`, aggregations, and comparisons. Understand why `NULL = NULL` is not true — it's `NULL`.

---

### Week 2: Mutating Data & Integrity

This week focuses on writing data correctly and enforcing that correctness at the database level.

- **Day 1**: Master `INSERT` — single rows, multi-row, `INSERT ... RETURNING`, `INSERT ... ON CONFLICT` (upsert). Practice all four forms.
- **Day 2**: Master `UPDATE` with `WHERE` conditions and `RETURNING`. Understand why an `UPDATE` without `WHERE` modifies every row — and practice identifying that mistake in advance.
- **Day 3**: Master `DELETE` and `TRUNCATE`. Understand the difference (MVCC, triggers, speed). Learn `DELETE ... RETURNING`.
- **Day 4**: Add constraints to tables: `PRIMARY KEY`, `UNIQUE`, `NOT NULL`, `CHECK`. Try inserting data that violates each and read the error messages. Understand what `DEFERRABLE` means.
- **Day 5**: Learn foreign keys. Create a two-table schema (`orders` + `order_items`) with a proper foreign key. Test `ON DELETE CASCADE` and `ON DELETE RESTRICT` behaviors.

---

### Week 3: Joins, Aggregations & Subqueries

> **This week is dense — the material here is the core of SQL fluency. Budget extra time if needed.**

- **Day 1**: Master `INNER JOIN` and `LEFT JOIN`. Use pagila: join `film` to `film_actor` to `actor`. Understand the difference in result sets when rows don't match.
- **Day 2**: Learn `RIGHT JOIN`, `FULL OUTER JOIN`, and `CROSS JOIN`. Understand when each is appropriate (FULL OUTER is rare; CROSS is rarer still).
- **Day 3**: Master aggregations: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING`. Write queries that answer: "How many films per rating?", "Which actors appear in more than 30 films?".
- **Day 4**: Learn subqueries: scalar subqueries in `SELECT`, subqueries in `WHERE` with `IN`, `EXISTS`, and `NOT EXISTS`. Rewrite each as a join and observe which reads more clearly.
- **Day 5**: Learn CTEs (`WITH` expressions). Rewrite a complex multi-join query using a CTE for readability. Understand that in Postgres 12+, CTEs are inlined by default (the optimizer can push predicates through them).

---

### Week 4: Schema Design, Indexes & Transactions

This week builds the "production mindset" — designing schemas that work at scale and writing queries that use indexes.

- **Day 1**: Study normalization: 1NF (atomic values), 2NF (no partial dependencies), 3NF (no transitive dependencies). Take a denormalized spreadsheet-style table and normalize it to 3NF.
- **Day 2**: Learn B-tree indexes. Create indexes and use `EXPLAIN` (not `EXPLAIN ANALYZE` yet — just the plan). See the difference between `Seq Scan` and `Index Scan`. Understand that indexes are not always used.
- **Day 3**: Learn partial indexes (`CREATE INDEX ... WHERE condition`) and expression indexes (`CREATE INDEX ... ON table(lower(email))`). Understand multi-column index column ordering.
- **Day 4**: Deep dive on transactions: `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`. Test isolation behaviors — open two `psql` sessions and run concurrent updates. See a dirty read attempt fail.
- **Day 5**: Learn isolation levels: `READ COMMITTED` (default), `REPEATABLE READ`, `SERIALIZABLE`. Write a test case that demonstrates a phantom read under `READ COMMITTED` and prevents it under `SERIALIZABLE`.

---

### Week 5: Query Optimization & Window Functions

This week shifts from "make it work" to "make it fast" — and introduces one of Postgres's most powerful features.

- **Day 1**: Learn `EXPLAIN ANALYZE` in depth: `cost`, `actual time`, `rows`, `loops`. Learn to identify the expensive nodes in a plan. Run it on 5 pagila queries and read the output.
- **Day 2**: Optimize a slow query: use `EXPLAIN ANALYZE` to find a missing index, add it, and observe the plan change. Practice this cycle three times on different queries.
- **Day 3**: Learn window functions: `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`. Write a query that ranks films by rental count within each rating category.
- **Day 4**: Learn `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`, and `SUM OVER`. Write a query that computes a running total of payments by customer over time.
- **Day 5**: Combine CTEs with window functions. Write a query that finds customers whose monthly spend has increased for three consecutive months.

---

### Week 6: Advanced Features & Production Concerns

This week covers the features that distinguish a Postgres practitioner from someone who just knows SQL.

- **Day 1**: Learn JSONB: store semi-structured data, query with `->` and `->>` operators, `jsonb_each`, `@>` containment, GIN indexes on JSONB. Compare query performance with and without a GIN index.
- **Day 2**: Learn table partitioning: create a `logs` table partitioned by month (range partitioning). Insert rows and observe which partition they land in. Query a partition directly vs. the parent.
- **Day 3**: Learn VACUUM and MVCC: understand why dead tuples exist, how autovacuum works, how to check table bloat with `pg_stat_user_tables`. Run `VACUUM ANALYZE` manually and observe the stats update.
- **Day 4**: Learn connection pooling. Understand why Postgres creates a process per connection and why that limits concurrency. Set up PgBouncer locally (transaction pooling mode). Connect through it.
- **Day 5**: Study replication concepts: streaming replication architecture, WAL, primary/replica setup. Set up a basic primary+replica with Docker. Read from the replica and write to the primary.

---

### Week 7: Migrations, Connecting from Code & Production Readiness

The final week ties the database into real applications and production operations.

- **Day 1**: Learn Flyway (or Liquibase): write versioned migration scripts (`V1__create_users.sql`, `V2__add_index.sql`). Run migrations forward and understand why rollback scripts matter.
- **Day 2**: Connect from application code: use a raw JDBC driver (Java), `psycopg2` (Python), or `pg` (Node). Write code that executes a parameterized query — understand why parameterized queries prevent SQL injection.
- **Day 3**: Learn connection management in apps: connection pools (`HikariCP`, `pgxpool`, `node-postgres`). Understand pool sizing: too small = latency, too large = Postgres OOM. Set `max_connections` and `shared_buffers` in `postgresql.conf`.
- **Day 4**: Production checklist: `pg_dump` / `pg_restore` backup and restore, `pg_stat_statements` for query monitoring, `log_min_duration_statement` for slow query logging. Do a full backup+restore drill.
- **Day 5**: Review everything. Write a schema from scratch for a real-world domain you know (an e-commerce site, a library, a blog). Add indexes, constraints, and a 5-migration sequence. This is your portfolio piece.

---

## Section 3 — Local Development Setup

### Prerequisites

- macOS, Linux, or Windows (with WSL2 recommended on Windows)
- ~500 MB disk space

### Installation

**macOS (recommended approach — use Homebrew):**

```bash
brew install postgresql@17
brew services start postgresql@17

# Add to PATH (add to ~/.zshrc or ~/.bashrc)
echo 'export PATH="/opt/homebrew/opt/postgresql@17/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

**Linux (Ubuntu/Debian):**

```bash
sudo apt install -y postgresql postgresql-contrib
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

**Any OS — Docker (cleanest for learning, avoids system conflicts):**

```bash
docker run -d \
  --name postgres \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=learning \
  -p 5432:5432 \
  postgres:17-alpine
```

### Verify It Works

```bash
# Connect with psql
psql -h localhost -U postgres -d learning
# (Docker: password is "secret")

# macOS Homebrew (no password by default):
psql -d postgres
```

Once in `psql`:

```sql
SELECT version();
-- PostgreSQL 17.x on ...

CREATE TABLE hello (id SERIAL PRIMARY KEY, message TEXT);
INSERT INTO hello (message) VALUES ('Hello, Postgres!');
SELECT * FROM hello;
```

### Load the Pagila Sample Database

Pagila is the Postgres port of the MySQL Sakila sample database — a DVD rental store. It's ideal for practicing joins and aggregations.

```bash
# Download and load (assumes psql is available)
git clone https://github.com/devrimgunduz/pagila.git
cd pagila
psql -h localhost -U postgres -c "CREATE DATABASE pagila;"
psql -h localhost -U postgres -d pagila -f pagila-schema.sql
psql -h localhost -U postgres -d pagila -f pagila-data.sql
```

### Recommended IDE / GUI Client

**TablePlus** (macOS/Windows/Linux) — clean, fast, supports Postgres natively, has a decent query editor. Free tier is functional enough for learning.

**DataGrip** (JetBrains) — the most powerful SQL IDE. Autocomplete, schema visualization, query explain plan viewer, and migration support. 30-day free trial; paid after that.

**pgAdmin 4** — free, open-source, browser-based. Ships with Postgres. Heavier but has every feature including the EXPLAIN visual plan viewer. Good for occasional use.

**psql itself** — I'd still recommend learning `psql` well alongside any GUI. For production access over SSH, a GUI won't save you.

Useful `psql` meta-commands:

```
\l          — list databases
\c dbname   — connect to database
\dt         — list tables in current schema
\d table    — describe table (columns, types, constraints, indexes)
\di         — list indexes
\e          — open last query in $EDITOR
\timing     — toggle query timing
\x          — toggle expanded (vertical) output
\?          — help on psql commands
\q          — quit
```

### Useful Dev Tools

| Tool | What it does |
|---|---|
| **pgcli** | `psql` replacement with autocomplete and syntax highlighting (`pip install pgcli`) |
| **pgBadger** | Postgres log analyzer — generates HTML reports of slow queries from `pg_log` files |
| **pgBench** | Built-in load testing tool — benchmarks your Postgres instance under simulated concurrent load |
| **pg_activity** | `top`-like interface for monitoring live Postgres queries (`pip install pg_activity`) |
| **Beekeeper Studio** | Open-source GUI client — good free alternative to TablePlus |

---

## Section 4 — Concept Deep-Dives

---

## 🟢 Basics

---

### 🟢 Data Model & psql CLI

**What it is**: PostgreSQL organizes data into *databases* → *schemas* → *tables* → *rows* → *columns*. Each column has a declared type, enforced at insert time. The `psql` command-line client is the most direct way to interact with Postgres — fast, scriptable, and always available.

**Why it matters**: Understanding the hierarchy (database → schema → table) prevents confusion about where your data lives. Fluency with `psql` is a practical superpower when you're debugging on a production server with no GUI available.

**How it works**:

```sql
-- Create a database (from your shell or from psql connected to postgres)
CREATE DATABASE bookstore;

-- In psql, connect to it
\c bookstore

-- The default schema is 'public'; you can create your own
CREATE SCHEMA catalog;

-- Create a table in the catalog schema
CREATE TABLE catalog.books (
    id          BIGSERIAL PRIMARY KEY,
    title       TEXT          NOT NULL,
    author      TEXT          NOT NULL,
    published   DATE,
    price       NUMERIC(10,2),
    in_stock    BOOLEAN       DEFAULT true
);

-- Inspect it
\d catalog.books

-- Search path — controls which schema is checked first (like $PATH for schemas)
SET search_path TO catalog, public;
SELECT * FROM books;   -- now works without schema prefix
```

**Common pitfalls**:
- Confusing "schema" with "database" — a database contains schemas; a schema contains tables. They're different levels of the hierarchy.
- Forgetting `\c dbname` in `psql` and running all queries against the wrong database — always check `\c` to see which database you're connected to.
- Creating everything in the `public` schema — fine for learning, but in multi-team or multi-tenant production apps, namespacing with schemas prevents naming collisions.

---
#### ✏️ Exercises

1. Create a database called `playground`. Inside it, create a `catalog` schema and a `products` table with at least 6 columns of different types. Insert 5 rows. List them with `SELECT *`.
2. Use `\d products` to inspect the table. Then use `\dt catalog.*` to list all tables in the catalog schema. Practice `\l`, `\dn`, `\di` until they feel natural.
3. Create a second schema called `archive`. Copy the table definition into `archive.products_archive`. Demonstrate that `SELECT * FROM products` resolves to `catalog.products` based on your `search_path`.

---

### 🟢 Data Types

**What it is**: Postgres has a much richer type system than most databases — beyond the basics, it includes arrays, JSONB, ranges, UUIDs, network address types, geometric types, and lets you create your own. Choosing the right type prevents a whole class of application bugs.

**Why it matters**: The type you pick determines valid values, storage size, index behavior, and what operators are available. Storing prices as `FLOAT` instead of `NUMERIC` is a classic mistake that causes rounding errors in financial calculations.

**How it works**:

```sql
CREATE TABLE type_showcase (
    -- Integers
    small_int   SMALLINT,           -- -32768 to 32767
    regular_int INTEGER,            -- -2B to 2B
    big_int     BIGINT,             -- -9.2 quintillion to 9.2 quintillion
    auto_id     BIGSERIAL,          -- auto-incrementing BIGINT (use this for PKs)

    -- Exact decimals (for money, measurements)
    price       NUMERIC(10, 2),     -- up to 10 digits, 2 after decimal — use for money
    -- NEVER use FLOAT/REAL for money — they are imprecise

    -- Text
    code        CHAR(3),            -- fixed length, right-padded with spaces
    name        VARCHAR(100),       -- variable length up to 100
    description TEXT,               -- unlimited length — prefer this over VARCHAR in Postgres

    -- Date / Time
    birth_date  DATE,               -- '2024-01-15'
    created_at  TIMESTAMPTZ,        -- timestamp WITH time zone — always use this over TIMESTAMP
    duration    INTERVAL,           -- '2 hours 30 minutes'

    -- Other
    id          UUID DEFAULT gen_random_uuid(),
    is_active   BOOLEAN DEFAULT true,
    tags        TEXT[],             -- array of text — Postgres-specific
    metadata    JSONB               -- binary JSON with indexing — prefer over JSON
);

-- Examples of type-specific operators
SELECT '2024-01-01'::DATE + INTERVAL '7 days';   -- date arithmetic
SELECT ARRAY['a','b','c'];
SELECT '{"name": "Alice"}'::JSONB -> 'name';     -- 'Alice'
```

**Common pitfalls**:
- Using `TIMESTAMP` instead of `TIMESTAMPTZ` — without timezone, Postgres stores the literal time with no zone context. When your app or server changes timezone, times shift. Always use `TIMESTAMPTZ`.
- Using `VARCHAR(n)` with an arbitrary limit like `VARCHAR(255)` — in Postgres, `TEXT` and `VARCHAR` have identical performance. The limit in `VARCHAR` exists only as a constraint, not a storage optimization. Use `TEXT` unless you actually need to enforce a length.
- Using `SERIAL` for new primary keys — `SERIAL` is a legacy shorthand. Use `GENERATED ALWAYS AS IDENTITY` (SQL standard) or `BIGSERIAL` for simplicity. For distributed systems, prefer `UUID`.

---
#### ✏️ Exercises

1. Create a `transactions` table with appropriate types for: an auto-generated UUID PK, amount (money), currency code (3-char), transaction timestamp with timezone, and a JSONB `metadata` column. Insert 5 rows.
2. Demonstrate NUMERIC precision vs FLOAT imprecision: `SELECT 0.1::FLOAT + 0.2::FLOAT` vs `SELECT 0.1::NUMERIC + 0.2::NUMERIC`. Observe the difference.
3. Create a table with a `TEXT[]` tags column. Insert rows with different tag arrays. Query rows where the tags array contains 'electronics' using the `@>` operator.

---

### 🟢 CRUD

**What it is**: The four fundamental data operations — `SELECT` (read), `INSERT` (create), `UPDATE` (modify), `DELETE` (remove). Postgres adds powerful extensions to each: `INSERT ... ON CONFLICT`, `UPDATE ... RETURNING`, `DELETE ... RETURNING`, and `MERGE` (Postgres 15+).

**Why it matters**: You'll write these thousands of times. Beyond the basics, `RETURNING` and `ON CONFLICT` (upsert) are patterns that every real application relies on.

**How it works**:

```sql
-- INSERT variants
INSERT INTO products (name, price) VALUES ('Keyboard', 79.99);

-- Multi-row insert
INSERT INTO products (name, price) VALUES
    ('Mouse', 29.99),
    ('Monitor', 399.99),
    ('Webcam', 89.99);

-- INSERT ... RETURNING (get back the generated id — crucial for app code)
INSERT INTO products (name, price) VALUES ('Headset', 149.99)
RETURNING id, name, created_at;

-- Upsert — insert, or update on conflict
INSERT INTO users (email, last_login) VALUES ('alice@example.com', NOW())
ON CONFLICT (email)
DO UPDATE SET last_login = EXCLUDED.last_login;
-- EXCLUDED.column refers to the row that was proposed for insert

-- UPDATE
UPDATE products SET price = price * 1.10 WHERE category = 'electronics';

-- UPDATE ... RETURNING
UPDATE products SET stock = stock - 1 WHERE id = 42 RETURNING id, stock;

-- DELETE
DELETE FROM products WHERE created_at < NOW() - INTERVAL '1 year';

-- DELETE ... RETURNING
DELETE FROM expired_sessions WHERE user_id = 7 RETURNING session_token;

-- TRUNCATE — fast delete of all rows (no WHERE clause; non-transactional by default)
TRUNCATE TABLE audit_log;
```

**Common pitfalls**:
- Writing `UPDATE table SET col = val` without a `WHERE` clause — updates every row. Always write the `WHERE` clause first, test it with a `SELECT`, then convert to `UPDATE`.
- Not using `RETURNING` in app code — without it, you need a second query to get the generated ID. `RETURNING` eliminates that round trip.
- Using `TRUNCATE` when you need transactional rollback — `TRUNCATE` is DDL; while it is transactional in Postgres (unlike MySQL), it acquires an ACCESS EXCLUSIVE lock, which is heavier than `DELETE`.

---
#### ✏️ Exercises

1. Write a query that inserts a new user, or updates their `last_login` if they already exist (upsert by email). Verify by running it twice with the same email.
2. Write an `UPDATE` that gives a 15% discount to all products in the 'accessories' category, but only if their current price is over $50. Use `RETURNING` to see which rows were affected.
3. Simulate a soft-delete pattern: add a `deleted_at TIMESTAMPTZ` column to a products table. Write `DELETE` to instead set `deleted_at = NOW()`, and write a `SELECT` that filters out soft-deleted rows.

---

### 🟢 Filtering & Sorting

**What it is**: `WHERE` filters rows before they're returned. `ORDER BY` sorts the result. `LIMIT` caps the number of rows. `OFFSET` skips rows (used for pagination — with caveats). Postgres supports rich operator sets: comparisons, `BETWEEN`, `IN`, `LIKE`, `ILIKE`, `SIMILAR TO`, and regular expressions.

**Why it matters**: The quality of your `WHERE` clause determines whether Postgres uses an index (fast) or scans the entire table (slow). Writing predicates that are index-friendly is a core skill.

**How it works**:

```sql
-- Basic comparisons
SELECT * FROM orders WHERE total > 100 AND status = 'pending';

-- BETWEEN (inclusive on both ends)
SELECT * FROM orders WHERE created_at BETWEEN '2024-01-01' AND '2024-12-31';

-- IN — more readable than a chain of ORs (and equally fast)
SELECT * FROM products WHERE category IN ('electronics', 'accessories', 'cables');

-- Pattern matching
SELECT * FROM customers WHERE email LIKE '%@gmail.com';    -- case-sensitive
SELECT * FROM customers WHERE name ILIKE 'alice%';         -- case-insensitive (Postgres extension)

-- NULL checks — use IS NULL / IS NOT NULL, never = NULL
SELECT * FROM orders WHERE shipped_at IS NULL;

-- ORDER BY — supports multiple columns, ASC/DESC per column, NULLS placement
SELECT name, price FROM products
ORDER BY category ASC, price DESC NULLS LAST;

-- Pagination — offset-based (easy but has issues with large offsets)
SELECT * FROM products ORDER BY id LIMIT 20 OFFSET 40;   -- page 3, 20-per-page

-- Keyset pagination (cursor-based — much faster for large tables)
SELECT * FROM products WHERE id > 12345 ORDER BY id LIMIT 20;
```

**Common pitfalls**:
- Using `OFFSET` for pagination on large tables — `OFFSET 100000 LIMIT 20` makes Postgres scan 100,020 rows to discard the first 100,000. Use keyset pagination (cursor-based) instead.
- Writing non-sargable predicates — `WHERE LOWER(email) = 'alice@example.com'` won't use an index on `email`. Create an expression index `ON users(LOWER(email))`, or store emails in lowercase.
- Forgetting that `LIKE` is case-sensitive — use `ILIKE` for case-insensitive matching in Postgres. For full-text search, `LIKE` is the wrong tool entirely; use `tsvector`/`tsquery`.

---
#### ✏️ Exercises

1. Using pagila: find all films rated 'PG' with a rental duration greater than 5 days and a replacement cost between $10 and $20. Order by title.
2. Implement two versions of pagination for a `products` table: offset-based (LIMIT/OFFSET) and keyset-based (WHERE id > last_id). Compare EXPLAIN ANALYZE output for page 100 of each.
3. Write a query that finds customers whose email domain is NOT in a given list (`'@test.com'`, `'@example.com'`). Use `NOT LIKE` and then rewrite using `NOT IN` with a subquery.

---

### 🟢 NULL Semantics

**What it is**: `NULL` in SQL represents the absence of a value — it is not zero, not empty string, not false. It is *unknown*. NULL propagates through expressions: `NULL + 1 = NULL`, `NULL = NULL` is `NULL` (not `true`). This breaks most developer intuitions coming from programming languages.

**Why it matters**: NULL-related bugs are among the most common in SQL code. Aggregation functions silently ignore NULLs. A single NULL in a `NOT IN (subquery)` makes the entire `NOT IN` return no rows. You must know this.

**How it works**:

```sql
-- NULL comparison always returns NULL (unknown), never TRUE or FALSE
SELECT NULL = NULL;    -- NULL
SELECT NULL IS NULL;   -- TRUE  ← correct way to check
SELECT NULL IS NOT NULL; -- FALSE

-- NULL in boolean logic (three-valued logic)
SELECT NULL AND true;   -- NULL
SELECT NULL OR true;    -- TRUE  ← NULL OR true is true
SELECT NULL AND false;  -- FALSE ← NULL AND false is false

-- NULL in aggregations — silently skipped
SELECT AVG(discount) FROM orders;   -- NULLs not counted in average or denominator!

-- NULL in NOT IN — the silent killer
SELECT * FROM orders WHERE customer_id NOT IN (SELECT id FROM banned_users);
-- If banned_users contains even ONE NULL row, this returns ZERO rows!
-- Use NOT EXISTS instead:
SELECT * FROM orders o
WHERE NOT EXISTS (SELECT 1 FROM banned_users b WHERE b.id = o.customer_id);

-- COALESCE — return first non-NULL value
SELECT COALESCE(phone, mobile, 'N/A') AS contact FROM customers;

-- NULLIF — return NULL if two values are equal (useful for division)
SELECT revenue / NULLIF(expenses, 0) FROM monthly_stats;  -- avoids division by zero

-- IS DISTINCT FROM — NULL-safe equality
SELECT * FROM products WHERE price IS DISTINCT FROM 0;   -- includes NULLs, unlike price != 0
```

**Common pitfalls**:
- Using `= NULL` instead of `IS NULL` — `WHERE col = NULL` always returns zero rows because the comparison evaluates to NULL, never TRUE.
- Using `NOT IN` with a subquery that might return NULLs — if the subquery returns any NULL, `NOT IN` returns no rows. This is a very common subtle bug. Always use `NOT EXISTS`.
- Assuming `COUNT(*)` and `COUNT(col)` are the same — `COUNT(*)` counts all rows; `COUNT(col)` counts only rows where `col` IS NOT NULL.

---
#### ✏️ Exercises

1. Create a table with 3 columns where each can be NULL. Insert rows with various combinations. Write queries using `IS NULL`, `IS NOT NULL`, `COALESCE`, and `NULLIF`.
2. Reproduce the `NOT IN` / NULL bug: create a table with a NULL row. Write a `NOT IN` query against it. Observe that it returns zero rows. Rewrite with `NOT EXISTS` and observe it works correctly.
3. Using pagila's `payment` table: compute the average payment amount, then add a NULL to the amounts (using a CTE or temp table). Show that `AVG` ignores NULLs and discuss when this matters.

---

### 🟢 Constraints

**What it is**: Constraints are rules enforced by the database engine — `PRIMARY KEY` (unique + not null), `UNIQUE`, `NOT NULL`, `CHECK` (arbitrary condition), and `FOREIGN KEY` (referential integrity). They fail at the database level, regardless of which application or user inserts data.

**Why it matters**: Constraints are your last line of defense for data integrity. Application-level validation can be bypassed by direct DB access, migration scripts, or bugs. Constraints cannot.

**How it works**:

```sql
CREATE TABLE orders (
    id          BIGSERIAL PRIMARY KEY,
    customer_id BIGINT    NOT NULL,
    total       NUMERIC(10,2) NOT NULL CHECK (total >= 0),
    status      TEXT      NOT NULL CHECK (status IN ('pending', 'paid', 'shipped', 'cancelled')),
    coupon_code TEXT      UNIQUE,           -- NULL is allowed (NULL != NULL for UNIQUE purposes)
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Table-level foreign key constraint
    CONSTRAINT fk_customer FOREIGN KEY (customer_id) REFERENCES customers(id)
        ON DELETE RESTRICT    -- prevent deleting customer if they have orders
        ON UPDATE CASCADE     -- if customer.id changes, update all order.customer_id values
);

-- Add a constraint to an existing table
ALTER TABLE orders ADD CONSTRAINT chk_no_future_order
    CHECK (created_at <= NOW());

-- Deferred constraints — checked at COMMIT, not at each statement (useful for circular refs)
ALTER TABLE departments ADD CONSTRAINT fk_manager
    FOREIGN KEY (manager_id) REFERENCES employees(id)
    DEFERRABLE INITIALLY DEFERRED;
```

**Common pitfalls**:
- Not adding foreign key constraints "for performance" — this is almost always the wrong tradeoff. FKs have minimal overhead and prevent orphaned rows, which cause subtle application bugs that are hard to debug.
- Using `CHECK (status IN ('a', 'b', 'c'))` for a long, evolving list — this is hard to change without `ALTER TABLE`. Consider a lookup table with a foreign key instead, or a Postgres `ENUM` type.
- Not understanding that `UNIQUE` allows multiple NULLs — `NULL IS NOT NULL` and `NULL != NULL`, so Postgres allows many NULL values in a UNIQUE column. To enforce only-one-NULL, use a partial unique index: `CREATE UNIQUE INDEX ON table(col) WHERE col IS NOT NULL`.

---
#### ✏️ Exercises

1. Create a `products` table with a `CHECK` constraint ensuring price is positive, a `UNIQUE` constraint on `sku`, and a `NOT NULL` on `name`. Try inserting data that violates each constraint and read the error.
2. Create `customers` and `orders` tables with a foreign key. Insert a customer, insert an order for them, then try to delete the customer. Observe `RESTRICT`. Change to `CASCADE` and repeat.
3. Add a constraint that prevents orders from being backdated more than 30 days (created_at must be >= NOW() - INTERVAL '30 days'). Make it `DEFERRABLE INITIALLY DEFERRED` and write a test that exercises the deferral.

---

## 🔵 Foundational

---

### 🔵 Joins

**What it is**: Joins combine rows from two or more tables based on a related column. `INNER JOIN` returns rows where the condition matches in both tables. `LEFT JOIN` returns all rows from the left table plus matching rows from the right (NULLs for no match). `FULL OUTER JOIN` returns all rows from both.

**Why it matters**: Almost every real query involves multiple tables. Knowing which join type to use — and understanding the result size implications — is fundamental to correct SQL.

**How it works**:

```sql
-- INNER JOIN — only rows that match in both tables
SELECT c.name, o.id, o.total
FROM customers c
INNER JOIN orders o ON o.customer_id = c.id
WHERE o.total > 100;

-- LEFT JOIN — all customers, even those with no orders
SELECT c.name, COUNT(o.id) AS order_count
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name;

-- FULL OUTER JOIN — all rows from both; NULLs for non-matching sides
SELECT c.name, o.id
FROM customers c
FULL OUTER JOIN orders o ON o.customer_id = c.id;

-- Self-join — join a table to itself (e.g., employee/manager hierarchy)
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON m.id = e.manager_id;

-- Multi-table join (pagila example)
SELECT a.first_name, a.last_name, f.title, f.rating
FROM actor a
JOIN film_actor fa ON fa.actor_id = a.actor_id
JOIN film f        ON f.film_id = fa.film_id
WHERE f.rating = 'PG'
ORDER BY a.last_name, f.title;
```

**Common pitfalls**:
- Using `LEFT JOIN` when `INNER JOIN` is intended — `LEFT JOIN` returns rows even with no match, which can produce unexpected NULLs in aggregations. Be deliberate about which you use.
- Forgetting the join condition (`ON`) — a missing or wrong join condition produces a cartesian product (every row matched with every other row), which can return millions of rows silently.
- Joining on columns of different types — Postgres will coerce types, but it can prevent index use. Always join on columns of the same type.

---
#### ✏️ Exercises

1. Using pagila: find all customers who have never rented a film (hint: `LEFT JOIN rental` where `rental.rental_id IS NULL`).
2. Using pagila: find the top 10 actors by total number of film appearances. Show the actor name and film count.
3. Write a self-join query on pagila's `film` table to find pairs of films with the same rating and the same length (±5 minutes). Exclude pairs where both sides are the same film.

---

### 🔵 Aggregations & Grouping

**What it is**: Aggregation functions (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `STRING_AGG`, `ARRAY_AGG`) collapse multiple rows into a single result. `GROUP BY` splits rows into buckets before aggregating. `HAVING` filters *after* aggregation (unlike `WHERE`, which filters before).

**Why it matters**: Reporting, dashboards, analytics — almost every business query involves aggregations. Understanding when to use `WHERE` vs. `HAVING` and how `GROUP BY` interacts with `SELECT` column lists is non-negotiable.

**How it works**:

```sql
-- Basic aggregations
SELECT
    COUNT(*)                    AS total_orders,
    COUNT(DISTINCT customer_id) AS unique_customers,
    SUM(total)                  AS revenue,
    AVG(total)                  AS avg_order_value,
    MIN(total)                  AS smallest_order,
    MAX(total)                  AS largest_order
FROM orders
WHERE created_at >= '2024-01-01';

-- GROUP BY
SELECT
    date_trunc('month', created_at) AS month,
    status,
    COUNT(*)                        AS order_count,
    SUM(total)                      AS revenue
FROM orders
GROUP BY 1, 2    -- 1 and 2 refer to column positions in SELECT
ORDER BY 1, 2;

-- HAVING — filter on aggregated results (can't use WHERE for this)
SELECT customer_id, COUNT(*) AS orders, SUM(total) AS lifetime_value
FROM orders
GROUP BY customer_id
HAVING SUM(total) > 1000    -- only customers with >$1000 in orders
ORDER BY lifetime_value DESC;

-- Useful aggregations unique to Postgres
SELECT
    STRING_AGG(name, ', ' ORDER BY name) AS product_list,
    ARRAY_AGG(id ORDER BY created_at)    AS ordered_ids
FROM products
GROUP BY category;

-- FILTER clause — conditional aggregation without subqueries
SELECT
    COUNT(*) FILTER (WHERE status = 'paid')    AS paid_count,
    COUNT(*) FILTER (WHERE status = 'pending') AS pending_count
FROM orders;
```

**Common pitfalls**:
- Putting a `HAVING` condition that could be a `WHERE` — `WHERE` filters before grouping (faster, can use indexes); `HAVING` filters after. If the condition doesn't involve an aggregate, put it in `WHERE`.
- Using `COUNT(col)` when you want `COUNT(*)` — `COUNT(col)` skips NULLs; `COUNT(*)` counts every row. Use `COUNT(*)` for row counts, `COUNT(col)` when you want to count non-null occurrences.
- Selecting non-aggregated, non-grouped columns — `SELECT name, COUNT(*) FROM products` fails (or in older databases, silently returns random values). Every column in `SELECT` must either be in `GROUP BY` or inside an aggregate function.

---
#### ✏️ Exercises

1. Using pagila: find the top 5 film categories by total rental revenue. Show category name, rental count, and total revenue.
2. Using pagila: for each month in the dataset, show total payments, average payment, and the number of unique customers who made a payment. Order by month.
3. Write a pivot-style query using `FILTER`: for each store in pagila, show the count of rentals by rating (`G`, `PG`, `PG-13`, `R`, `NC-17`) as separate columns.

---

### 🔵 Schema Design & Normalization

**What it is**: Normalization is the process of organizing tables to minimize redundancy and ensure data consistency. The normal forms (1NF, 2NF, 3NF) are rules that progressively eliminate different types of dependency problems. Denormalization — deliberately breaking normal form — is sometimes the right call for read-heavy workloads.

**Why it matters**: A poorly designed schema causes cascading problems: update anomalies (change data in one place, it's stale elsewhere), insert anomalies, delete anomalies, and eventually inconsistent data that's expensive to fix.

**How it works**:

```
-- Bad design (unnormalized): all in one table
orders (order_id, customer_name, customer_email, customer_city,
        product_sku, product_name, product_category, quantity, price)

Problems:
- customer_email appears on every row for the same customer → update anomaly
- deleting the last order for a customer loses their data → delete anomaly
- can't record a product without an order → insert anomaly

-- Better design (3NF)
customers (id, name, email, city)
products  (id, sku, name, category, unit_price)
orders    (id, customer_id → customers, order_date, status)
order_items (id, order_id → orders, product_id → products, quantity, unit_price_at_time)
```

```sql
-- Practical 3NF e-commerce schema
CREATE TABLE customers (
    id      BIGSERIAL PRIMARY KEY,
    email   TEXT UNIQUE NOT NULL,
    name    TEXT NOT NULL,
    city    TEXT
);

CREATE TABLE products (
    id       BIGSERIAL PRIMARY KEY,
    sku      TEXT UNIQUE NOT NULL,
    name     TEXT NOT NULL,
    category TEXT,
    price    NUMERIC(10,2) NOT NULL
);

CREATE TABLE orders (
    id          BIGSERIAL PRIMARY KEY,
    customer_id BIGINT NOT NULL REFERENCES customers(id),
    status      TEXT NOT NULL DEFAULT 'pending',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE order_items (
    id           BIGSERIAL PRIMARY KEY,
    order_id     BIGINT NOT NULL REFERENCES orders(id),
    product_id   BIGINT NOT NULL REFERENCES products(id),
    quantity     INTEGER NOT NULL CHECK (quantity > 0),
    unit_price   NUMERIC(10,2) NOT NULL  -- snapshot of price at order time
);
```

**Common pitfalls**:
- Over-normalizing for read-heavy workloads — 3NF is great for writes; for analytics, denormalized star schemas or materialized views often make more sense. Know your read/write ratio.
- Not capturing point-in-time values — the `unit_price` on `order_items` is a snapshot, not a reference to the current `products.price`. If you reference the product price directly and it changes, your historical order totals change. Always snapshot prices at order creation.
- Ignoring `created_at` and `updated_at` columns — add these to every table from the start. You will always regret not having them.

---
#### ✏️ Exercises

1. Take this denormalized table: `employees(emp_id, emp_name, dept_id, dept_name, dept_budget, project_id, project_name, hours_worked)`. Normalize it to 3NF. Draw the tables, then implement in SQL.
2. Add `created_at TIMESTAMPTZ DEFAULT NOW()` and `updated_at TIMESTAMPTZ DEFAULT NOW()` to a table. Write a trigger that automatically sets `updated_at` to `NOW()` on every update.
3. Design a schema for a blog platform: users, posts, tags, and comments. Use a join table for post/tag many-to-many. Add appropriate constraints, indexes, and timestamp columns.

---

### 🔵 Indexes

**What it is**: An index is a separate data structure that allows Postgres to find rows without scanning the entire table. The default index type is B-tree (good for equality and range queries). Postgres also supports GIN (for JSONB, arrays, full-text), GiST (geometric, ranges), BRIN (large time-series tables), and hash indexes.

**Why it matters**: A query that takes 10 seconds on a 10-million-row table with a seq scan takes 1 millisecond with an index. Understanding when indexes are used — and when they're not — is the most impactful performance skill in this guide.

**How it works**:

```sql
-- Basic B-tree index
CREATE INDEX idx_orders_customer_id ON orders(customer_id);
CREATE INDEX idx_orders_created_at  ON orders(created_at DESC);

-- Composite index (column order matters!)
-- Good for: WHERE status = 'pending' AND created_at > ...
-- NOT used for: WHERE created_at > ...  (leading column must be in WHERE)
CREATE INDEX idx_orders_status_created ON orders(status, created_at);

-- Partial index — only indexes rows matching a condition; smaller, faster
CREATE INDEX idx_active_users ON users(email) WHERE deleted_at IS NULL;

-- Expression index — index the result of a function
CREATE INDEX idx_users_lower_email ON users(LOWER(email));
-- Now: WHERE LOWER(email) = 'alice@example.com'  uses the index

-- Check which queries use (or don't use) an index
EXPLAIN SELECT * FROM orders WHERE customer_id = 42;
-- Look for: "Index Scan using idx_orders_customer_id"
-- vs:       "Seq Scan on orders"  ← no index used

-- When Postgres chooses NOT to use an index (it's not a bug):
-- - The table is small (seq scan is faster for tiny tables)
-- - The query matches a large fraction of rows (many NULLs, low cardinality)
-- - The statistic estimates are stale (run ANALYZE to update)

-- List all indexes on a table
\d orders
-- or:
SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'orders';
```

**Common pitfalls**:
- Adding indexes on every column "just in case" — indexes consume storage and slow down writes. Add them only when you have a query that needs them.
- Expecting an index on `LOWER(email)` to be used for `WHERE email = 'Alice@example.com'` — it won't. You need an expression index on `LOWER(email)` or to store emails pre-lowercased.
- Not running `ANALYZE` after loading large amounts of data — Postgres query planner uses statistics that can become stale. `ANALYZE tablename` updates them. `VACUUM ANALYZE` does both.

---
#### ✏️ Exercises

1. On pagila's `payment` table: run `EXPLAIN ANALYZE SELECT * FROM payment WHERE customer_id = 341`. Observe whether an index is used. Create an index on `customer_id` and run it again. Compare the plans and actual times.
2. Create a `users` table with 1 million rows (use `generate_series`). Create a partial index on `email` where `deleted_at IS NULL`. Compare EXPLAIN output for queries on active vs. deleted users.
3. Add a composite index to `order_items(order_id, product_id)`. Write 3 different queries and predict which will use the index before running EXPLAIN. Check your predictions.

---

### 🔵 Transactions & ACID

**What it is**: A transaction is a group of SQL statements that succeed or fail as a unit. ACID properties guarantee: **A**tomicity (all or nothing), **C**onsistency (constraints remain satisfied), **I**solation (concurrent transactions don't see each other's partial work), **D**urability (committed data survives crashes). Postgres implements isolation via MVCC (Multi-Version Concurrency Control).

**Why it matters**: Without transactions, a network failure midway through a transfer could debit one account without crediting another. Transactions are the foundation of data correctness in concurrent systems.

**How it works**:

```sql
-- Basic transaction
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;   -- both succeed together

-- If something goes wrong, rollback
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
-- Oh no, account 2 doesn't exist
ROLLBACK;   -- first update is also undone

-- SAVEPOINT — partial rollback within a transaction
BEGIN;
INSERT INTO orders (customer_id, total) VALUES (1, 99.99);
SAVEPOINT order_placed;
INSERT INTO payments (order_id, amount) VALUES (currval('orders_id_seq'), 99.99);
-- payment failed — roll back to savepoint, keep the order
ROLLBACK TO SAVEPOINT order_placed;
-- now handle the payment differently
COMMIT;   -- only the order insert is committed

-- Isolation levels (set per-transaction)
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
-- Within this transaction, all reads see data as of transaction start
-- Even if other transactions commit new data
COMMIT;
```

**Concurrency phenomena and which isolation level prevents them**:

| Phenomenon | Read Committed | Repeatable Read | Serializable |
|---|---|---|---|
| Dirty reads | ✅ prevented | ✅ prevented | ✅ prevented |
| Non-repeatable reads | ❌ possible | ✅ prevented | ✅ prevented |
| Phantom reads | ❌ possible | ✅ prevented* | ✅ prevented |
| Serialization anomalies | ❌ possible | ❌ possible | ✅ prevented |

> *Postgres's REPEATABLE READ also prevents phantom reads due to MVCC — better than the SQL standard requires.

**Common pitfalls**:
- Using `READ COMMITTED` and assuming reads are consistent throughout a long transaction — they're not. Each statement re-reads the latest committed data. Use `REPEATABLE READ` or `SERIALIZABLE` for consistency across multiple reads.
- Holding long transactions open while waiting on user input or network calls — this holds locks and bloats the dead-tuple count. Keep transactions as short as possible.
- Catching exceptions and continuing the transaction — in Postgres, after an error, the transaction is in an "aborted" state. You must `ROLLBACK` (or use a `SAVEPOINT`) before executing new statements.

---
#### ✏️ Exercises

1. Simulate a bank transfer in two `psql` sessions: session 1 begins a transaction and debits account A. Before committing, session 2 reads account A's balance. Observe that session 2 sees the old balance (READ COMMITTED isolation).
2. Reproduce a lost update: two sessions read the same counter, both add 1, both write back. Demonstrate the bug. Fix it using `SELECT ... FOR UPDATE` (row-level locking) and verify both increments are applied.
3. Test serializable isolation: write two transactions that each read a value, perform a computation, and write back a result that depends on what the other reads. Observe the serialization failure (`ERROR: could not serialize`). Handle the retry in application code.

---

### 🔵 Migrations

**What it is**: A database migration is a versioned, ordered SQL script that evolves your schema over time. Tools like Flyway and Liquibase track which migrations have been applied (in a metadata table) and run only the new ones. This makes schema changes reproducible, reviewable, and safe across teams.

**Why it matters**: Without migrations, schema changes are applied manually, inconsistently, and irreproducibly. When you need to set up a new environment or onboard a developer, migrations let you go from empty database to production schema with a single command.

**How it works**:

```
# Flyway directory structure
db/migration/
    V1__create_users_table.sql
    V2__add_email_index.sql
    V3__create_orders_table.sql
    V4__add_status_to_orders.sql
```

```sql
-- V1__create_users_table.sql
CREATE TABLE users (
    id         BIGSERIAL PRIMARY KEY,
    email      TEXT UNIQUE NOT NULL,
    name       TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- V4__add_status_to_orders.sql
ALTER TABLE orders ADD COLUMN status TEXT NOT NULL DEFAULT 'pending';
-- Add the column with a DEFAULT so existing rows get a value immediately
-- (In Postgres 11+, adding a column with a constant default is instant — no table rewrite)
```

```bash
# Flyway (Java-based, works with any language via CLI)
flyway -url=jdbc:postgresql://localhost/mydb \
       -user=postgres -password=secret migrate

# Liquibase (supports XML, YAML, JSON, and SQL formats)
liquibase update

# Manual with psql (simple but no tracking)
psql -d mydb -f db/migration/V5__new_table.sql
```

**Zero-downtime migration patterns** (critical for production):

```sql
-- Adding a NOT NULL column safely (adding with DEFAULT is instant in PG 11+)
ALTER TABLE users ADD COLUMN locale TEXT NOT NULL DEFAULT 'en';

-- Renaming a column safely (do it in 3 deployments):
-- Deploy 1: add new column, write to both old and new
-- Deploy 2: backfill new column, read from new column
-- Deploy 3: drop old column
```

**Common pitfalls**:
- Writing `V1__init.sql` and then hand-editing it — Flyway checksums migration files; editing an already-applied migration causes an error. Write new migrations instead.
- Running migrations as part of application startup in multi-instance deployments — two instances starting simultaneously can both try to apply the same migration. Use a separate migration step in your deploy pipeline, or use Flyway's distributed locks.
- Not testing rollback — write rollback scripts even if you don't plan to use them. When a bad migration hits production, you'll want them.

---
#### ✏️ Exercises

1. Create a Flyway project (use the CLI or Maven plugin). Write 5 migration files that build a blog database schema incrementally. Run `flyway migrate` and `flyway info` after each.
2. Simulate a bad migration: apply a migration that adds a `NOT NULL` column without a default to a table with existing rows. Observe the error. Write the correct migration that adds the column with a default first, then backfills, then adds the constraint.
3. Write a migration that adds an index `CONCURRENTLY` — `CREATE INDEX CONCURRENTLY idx_name ON table(col)` — which does not lock the table during creation. Explain why this matters for production deployments.

---

### 🔵 Subqueries & CTEs

**What it is**: A subquery is a `SELECT` nested inside another statement. A CTE (Common Table Expression, written with `WITH`) is a named subquery that can be referenced multiple times in the same query. CTEs improve readability and allow recursive queries.

**Why it matters**: Subqueries and CTEs are how you build complex, multi-step logic in SQL without multiple round trips to the database. Recursive CTEs are the only practical way to query hierarchical data (org charts, folder trees, bill of materials) in SQL.

**How it works**:

```sql
-- Scalar subquery in SELECT — returns one value per row
SELECT
    name,
    price,
    (SELECT AVG(price) FROM products) AS avg_price,
    price - (SELECT AVG(price) FROM products) AS diff_from_avg
FROM products;

-- Subquery in WHERE with IN
SELECT name FROM customers
WHERE id IN (
    SELECT DISTINCT customer_id FROM orders WHERE total > 500
);

-- EXISTS — often faster than IN for large subqueries
SELECT name FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.id AND o.total > 500
);

-- CTE (WITH clause) — name a query for reuse and readability
WITH high_value_customers AS (
    SELECT customer_id, SUM(total) AS lifetime_value
    FROM orders
    GROUP BY customer_id
    HAVING SUM(total) > 1000
),
recent_orders AS (
    SELECT customer_id, COUNT(*) AS recent_count
    FROM orders
    WHERE created_at > NOW() - INTERVAL '90 days'
    GROUP BY customer_id
)
SELECT c.name, hvc.lifetime_value, COALESCE(ro.recent_count, 0) AS recent_orders
FROM customers c
JOIN high_value_customers hvc ON hvc.customer_id = c.id
LEFT JOIN recent_orders ro    ON ro.customer_id = c.id
ORDER BY hvc.lifetime_value DESC;

-- Recursive CTE — for hierarchical data
WITH RECURSIVE org_chart AS (
    -- Base case: the CEO (no manager)
    SELECT id, name, manager_id, 1 AS level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- Recursive case: employees reporting to someone in the CTE
    SELECT e.id, e.name, e.manager_id, oc.level + 1
    FROM employees e
    JOIN org_chart oc ON oc.id = e.manager_id
)
SELECT level, name FROM org_chart ORDER BY level, name;
```

**Common pitfalls**:
- Correlated subqueries in `SELECT` that execute once per row — `SELECT (SELECT COUNT(*) FROM orders WHERE customer_id = c.id) FROM customers` runs the subquery for every customer. Rewrite with a `LEFT JOIN` + aggregation.
- Not knowing that in Postgres 12+, CTEs are inlined by default — the optimizer can push predicates through them. In Postgres 11 and earlier, CTEs were optimization fences (no predicate pushdown). Use `WITH ... AS MATERIALIZED` to force the old behavior when needed.
- Writing deeply nested subqueries — if you have more than 2 levels of nesting, reach for a CTE. Your future self will thank you.

---
#### ✏️ Exercises

1. Using pagila: rewrite a subquery that finds films with above-average rental duration using (a) a scalar subquery in WHERE, (b) EXISTS, and (c) a CTE. Observe EXPLAIN output for each.
2. Write a recursive CTE to generate a date series for every day in the last 30 days. Join it against pagila's `payment` table to produce a report with $0 for days with no payments (don't drop days with no data).
3. Using pagila: use a CTE chain to find (1) total rentals per film, (2) average rentals per category, and (3) films that are more than 20% above their category average. Do it in one query with two CTEs.

---

## 🔴 Advanced

---

### 🔴 Query Optimization & EXPLAIN ANALYZE

**What it is**: `EXPLAIN` shows the query plan — how Postgres intends to execute a query. `EXPLAIN ANALYZE` executes the query and shows both the planned and actual statistics (rows, timing). Reading and acting on query plans is the primary tool for performance investigation.

**Why it matters**: A 10-second query usually has an obvious fix once you look at the plan. Almost every production performance incident involving Postgres comes down to a missing index, a bad join order, or stale statistics — all visible in the plan.

**How it works**:

```sql
-- Basic EXPLAIN ANALYZE
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT c.name, COUNT(o.id) AS order_count
FROM customers c
JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name
HAVING COUNT(o.id) > 5;
```

Reading the plan (output excerpt):
```
HashAggregate  (cost=1234.56..1345.67 rows=891 width=40)
               (actual time=42.3..43.1 rows=234 loops=1)
  Filter: (count(o.id) > 5)
  ->  Hash Join  (cost=...)
      (actual time=15.2..38.4 rows=50000 loops=1)
        Hash Cond: (o.customer_id = c.id)
        ->  Seq Scan on orders o    ← ⚠️ Seq Scan on orders — missing index?
            (actual time=0.05..12.3 rows=50000 loops=1)
        ->  Hash  (...)
              ->  Seq Scan on customers c
```

Key things to look for:
- **Seq Scan on a large table** — usually means missing index
- **rows estimate vs. actual rows far apart** — stale statistics; run `ANALYZE`
- **Nested Loop on large sets** — might need a Hash Join instead; usually the planner gets this right if statistics are fresh
- **High `actual time` on a specific node** — that's your bottleneck

```sql
-- Use explain.depesz.com or explain.dalibo.com to visualize plans visually
-- Paste EXPLAIN output there for a color-coded breakdown

-- Force index use to test (normally let the planner decide)
SET enable_seqscan = off;
EXPLAIN ANALYZE SELECT ...;
RESET enable_seqscan;
```

**Common pitfalls**:
- Using `EXPLAIN` without `ANALYZE` and treating estimated costs as actual performance — estimates can be wildly wrong with stale statistics. Always use `ANALYZE` when diagnosing production issues.
- Optimizing a query that runs once and takes 200ms — focus optimization effort on queries called thousands of times per second. Use `pg_stat_statements` to find the high-frequency, high-total-time queries.
- Blindly adding indexes when the planner does a seq scan — sometimes the planner is right (small table, high selectivity). Trust `EXPLAIN ANALYZE` timings, not just "it did a Seq Scan."

---
#### ✏️ Exercises

1. Enable `pg_stat_statements` extension. Run 20 minutes of mixed queries against pagila. Query `pg_stat_statements` to find the top 5 queries by total execution time. Optimize one of them.
2. Deliberately create a slow query by joining three pagila tables without the benefit of indexes (temporarily `DROP INDEX`). Compare `EXPLAIN ANALYZE` before and after restoring the index.
3. Find a query where the planner's row estimate is off by 10x or more. Run `ANALYZE` on the relevant tables and re-run `EXPLAIN ANALYZE`. Observe the estimate improve.

---

### 🔴 Window Functions

**What it is**: Window functions compute a value across a set of rows related to the current row — without collapsing the rows (unlike `GROUP BY`). The `OVER (PARTITION BY ... ORDER BY ...)` clause defines the window. Functions include ranking (`ROW_NUMBER`, `RANK`, `DENSE_RANK`), offset (`LAG`, `LEAD`), and aggregates (`SUM`, `AVG`, `COUNT`) over the window.

**Why it matters**: Window functions replace queries that previously required self-joins or correlated subqueries. They're the right tool for running totals, moving averages, rank within groups, and period-over-period comparisons.

**How it works**:

```sql
-- ROW_NUMBER, RANK, DENSE_RANK
SELECT
    name,
    category,
    price,
    ROW_NUMBER() OVER (PARTITION BY category ORDER BY price DESC) AS row_num,
    RANK()       OVER (PARTITION BY category ORDER BY price DESC) AS rank,
    DENSE_RANK() OVER (PARTITION BY category ORDER BY price DESC) AS dense_rank
FROM products;
-- ROW_NUMBER: 1,2,3,4 (always unique)
-- RANK: 1,1,3,4 (gaps after ties)
-- DENSE_RANK: 1,1,2,3 (no gaps)

-- Running total
SELECT
    payment_date::DATE,
    amount,
    SUM(amount) OVER (ORDER BY payment_date) AS running_total
FROM payments
ORDER BY payment_date;

-- LAG and LEAD — access previous/next row's value
SELECT
    month,
    revenue,
    LAG(revenue)  OVER (ORDER BY month) AS prev_month_revenue,
    revenue - LAG(revenue) OVER (ORDER BY month) AS month_over_month_change
FROM monthly_revenue;

-- Named window (reuse the same OVER clause)
SELECT
    name, category, price,
    AVG(price) OVER w  AS avg_in_category,
    MAX(price) OVER w  AS max_in_category
FROM products
WINDOW w AS (PARTITION BY category);

-- Top N per group — the classic use case for ROW_NUMBER
SELECT name, category, price
FROM (
    SELECT
        name, category, price,
        ROW_NUMBER() OVER (PARTITION BY category ORDER BY price DESC) AS rn
    FROM products
) ranked
WHERE rn <= 3;   -- top 3 products per category
```

**Common pitfalls**:
- Confusing `RANK` and `DENSE_RANK` — `RANK` skips numbers after ties (1,1,3); `DENSE_RANK` doesn't (1,1,2). Use `DENSE_RANK` when you want "2nd place" even when there's a tie for 1st.
- Trying to filter on a window function value in `WHERE` — you can't. Window functions are evaluated after `WHERE`. Use a subquery or CTE and filter in the outer query.
- Not specifying `ORDER BY` in the window when using `LAG`/`LEAD` — without `ORDER BY`, the "previous" row is undefined. Always specify an explicit ordering.

---
#### ✏️ Exercises

1. Using pagila: for each customer, compute their total payments, rank them within their store, and flag the top 10% as "VIP". Output customer name, total, rank, and VIP flag.
2. Using pagila: compute a 7-day rolling average of daily payment totals. (Hint: `AVG(daily_total) OVER (ORDER BY day ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)`).
3. Find customers who rented more films this month than any previous month they've been a customer (hint: `LAG` over a monthly partition, or compare current month count to `MAX` of all prior months).

---

### 🔴 JSONB & Advanced Types

**What it is**: Postgres's `JSONB` stores JSON in a decomposed binary format that's fast to query and can be indexed. Unlike the `JSON` type (which stores raw text), `JSONB` validates JSON on insert, strips duplicate keys, and supports GIN indexes for arbitrary key/value searches. Postgres also has arrays (`TEXT[]`, `INT[]`), range types (`tstzrange`, `numrange`), and the `pg_trgm` extension for fuzzy text search.

**Why it matters**: Real-world data is often semi-structured. Reaching for a separate document database (MongoDB) to handle flexible schemas when Postgres can do it — with ACID, joins, and SQL — is often the wrong choice.

**How it works**:

```sql
CREATE TABLE products (
    id       BIGSERIAL PRIMARY KEY,
    name     TEXT NOT NULL,
    metadata JSONB   -- flexible attributes: color, size, specs, etc.
);

INSERT INTO products (name, metadata) VALUES
    ('Laptop', '{"brand": "Apple", "ram_gb": 16, "tags": ["portable", "premium"]}'),
    ('Monitor', '{"brand": "Dell", "resolution": "4K", "tags": ["desktop", "display"]}');

-- Operators
SELECT metadata -> 'brand'        FROM products;   -- returns JSON: "Apple"
SELECT metadata ->> 'brand'       FROM products;   -- returns TEXT: Apple
SELECT metadata -> 'tags' -> 0    FROM products;   -- first element of tags array
SELECT metadata #>> '{tags,0}'    FROM products;   -- same, using path syntax

-- Containment — the most useful JSONB operator
SELECT * FROM products WHERE metadata @> '{"brand": "Apple"}';

-- Key existence
SELECT * FROM products WHERE metadata ? 'resolution';

-- Querying nested values
SELECT * FROM products WHERE (metadata ->> 'ram_gb')::INT > 8;

-- GIN index — makes @> and ? operators fast at scale
CREATE INDEX idx_products_metadata ON products USING GIN(metadata);

-- Modifying JSONB
UPDATE products SET metadata = metadata || '{"in_stock": true}' WHERE id = 1;
UPDATE products SET metadata = jsonb_set(metadata, '{ram_gb}', '32') WHERE id = 1;

-- Arrays
SELECT * FROM products WHERE metadata->'tags' @> '["premium"]';

-- pg_trgm — trigram-based fuzzy search
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_products_name_trgm ON products USING GIN(name gin_trgm_ops);
SELECT * FROM products WHERE name % 'labtop';   -- finds 'Laptop' despite typo
```

**Common pitfalls**:
- Using `JSON` instead of `JSONB` — `JSON` stores the raw text, revalidates on every access, and can't be indexed. Use `JSONB` almost always.
- Querying JSONB columns without a GIN index on large tables — `WHERE metadata @> '{...}'` does a seq scan without the index. Always add a GIN index if you query JSONB frequently.
- Abusing JSONB for data that should be a proper column — if you query a JSON key in `WHERE` clauses frequently, and the key is present in every row, promote it to a real column. JSONB is for genuinely variable, sparse attributes.

---
#### ✏️ Exercises

1. Create a `products` table with a `JSONB` specs column. Insert 10 products with different attributes (some with color, some with weight, some with dimensions). Write queries using `@>`, `->>`, and `?`.
2. Create a GIN index on the JSONB column. Run `EXPLAIN ANALYZE` on a `@>` containment query before and after the index. Compare plans.
3. Build a flexible product filtering API in SQL: given a `JSONB` filter object like `'{"brand": "Apple", "ram_gb": 16}'`, write a query that finds products matching all specified attributes using `@>`.

---

### 🔴 Partitioning

**What it is**: Table partitioning splits a logically single table into multiple physical child tables based on a column's value (range, list, or hash). Queries that filter on the partition key can skip entire child tables (partition pruning), making them dramatically faster on huge datasets.

**Why it matters**: Once a table grows past ~100 million rows, partitioning becomes a practical tool for keeping query performance predictable, enabling faster `VACUUM`, and simplifying data retention (dropping old partitions is instant).

**How it works**:

```sql
-- Range partitioning by month — typical for time-series / log tables
CREATE TABLE events (
    id         BIGSERIAL,
    occurred_at TIMESTAMPTZ NOT NULL,
    type       TEXT,
    payload    JSONB
) PARTITION BY RANGE (occurred_at);

-- Create partitions (do this in advance or via automation)
CREATE TABLE events_2024_01 PARTITION OF events
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE events_2024_02 PARTITION OF events
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');

-- Postgres routes INSERTs to the correct partition automatically
INSERT INTO events (occurred_at, type) VALUES ('2024-01-15', 'login');
-- → lands in events_2024_01

-- Partition pruning — only relevant partitions are scanned
EXPLAIN SELECT * FROM events WHERE occurred_at >= '2024-01-01' AND occurred_at < '2024-02-01';
-- Plan shows: "Append" with only events_2024_01 scanned

-- Instant partition drop (vs. DELETE with MVCC overhead)
DROP TABLE events_2023_01;   -- milliseconds, no VACUUM needed

-- List partitioning — for a fixed set of categories
CREATE TABLE orders (
    id     BIGSERIAL,
    region TEXT NOT NULL,
    total  NUMERIC
) PARTITION BY LIST (region);

CREATE TABLE orders_us  PARTITION OF orders FOR VALUES IN ('US');
CREATE TABLE orders_eu  PARTITION OF orders FOR VALUES IN ('DE', 'FR', 'UK');
CREATE TABLE orders_other PARTITION OF orders DEFAULT;  -- catch-all
```

**Common pitfalls**:
- Partitioning tables that don't need it — a 1-million-row table doesn't need partitioning. The overhead (query planning, partition management) isn't worth it. Partition at 50M+ rows, or when you have a specific data lifecycle need.
- Not including the partition key in the primary key — Postgres requires the partition key to be part of the primary key (or unique constraint) on a partitioned table.
- Forgetting to create indexes on child partitions — indexes defined on the parent table apply to new partitions created after the index, but you may need to explicitly add them to old partitions. In Postgres 11+, indexes on the parent propagate automatically.

---
#### ✏️ Exercises

1. Create a `logs` table partitioned by month. Write a script that creates 12 monthly partitions for the current year. Insert data across multiple months and verify it lands in the right partition with `SELECT tableoid::regclass, * FROM logs LIMIT 20`.
2. Compare query performance on a partitioned vs. non-partitioned table with 5 million rows. Run `EXPLAIN ANALYZE SELECT * FROM logs WHERE occurred_at BETWEEN '2024-03-01' AND '2024-04-01'` on both. Observe partition pruning.
3. Simulate data retention: drop the oldest monthly partition and observe it takes milliseconds. Compare to `DELETE FROM logs WHERE occurred_at < '2024-01-01'` on the non-partitioned version using `EXPLAIN ANALYZE`.

---

### 🔴 Replication & High Availability

**What it is**: Postgres streaming replication continuously ships WAL (Write-Ahead Log) records from a primary server to one or more standby servers. Standbys can serve read-only queries. Logical replication (Postgres 10+) replicates at the row level and can replicate between different Postgres versions or to specific tables.

**Why it matters**: A single database server is a single point of failure. Replication provides a hot standby for failover and offloads read traffic. This is the first step toward any production HA setup.

**How it works**:

```bash
# Quick primary+replica setup with Docker Compose
cat > compose.yaml << 'EOF'
services:
  primary:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: secret
      POSTGRES_REPLICATION_USER: replicator
      POSTGRES_REPLICATION_PASSWORD: replpass
    command: >
      postgres
      -c wal_level=replica
      -c max_wal_senders=3
      -c hot_standby=on

  replica:
    image: postgres:17
    environment:
      PGUSER: postgres
      PGPASSWORD: secret
    command: >
      bash -c "
        pg_basebackup -h primary -U replicator -D /var/lib/postgresql/data -Fp -Xs -P
        echo 'primary_conninfo = host=primary' > /var/lib/postgresql/data/postgresql.auto.conf
        touch /var/lib/postgresql/data/standby.signal
        postgres
      "
    depends_on: [primary]
EOF
docker compose up -d
```

```sql
-- Check replication status on primary
SELECT * FROM pg_stat_replication;
-- Shows connected standbys, WAL positions, lag

-- Check on replica
SELECT pg_is_in_recovery();   -- TRUE on replica
SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag;

-- Logical replication (replicate specific tables)
-- On primary:
CREATE PUBLICATION my_pub FOR TABLE orders, customers;
-- On subscriber:
CREATE SUBSCRIPTION my_sub
    CONNECTION 'host=primary dbname=mydb user=replicator password=replpass'
    PUBLICATION my_pub;
```

**Common pitfalls**:
- Assuming a replica can be promoted instantly with zero data loss — there is always a replication lag. Use synchronous replication (`synchronous_commit = on`) if you can't tolerate any data loss, at the cost of write latency.
- Not monitoring replication lag — a replica that's 10 minutes behind is not useful for failover. Alert on `replication_lag > 30 seconds`.
- Sending all writes to the replica in an emergency and wondering why they fail — standbys are read-only while in recovery. Promotion to primary is a deliberate, manual (or automated-via-Patroni) operation.

---
#### ✏️ Exercises

1. Set up the Docker Compose primary+replica above. Write to the primary, then query the replica and verify the data appears within a few seconds.
2. Measure replication lag: insert 100,000 rows rapidly to the primary. On the replica, poll `pg_last_xact_replay_timestamp()` every second and plot the lag.
3. Set up logical replication between two Postgres instances. Replicate only the `orders` table. Insert to both instances and observe that only the published table's changes flow to the subscriber.

---

### 🔴 Connection Pooling (PgBouncer)

**What it is**: Postgres spawns a new OS process for each client connection. Each process uses ~5–10 MB of RAM. At 500 connections, that's 2.5–5 GB just for connection overhead. PgBouncer is a lightweight proxy that maintains a small pool of real Postgres connections and multiplexes many application connections onto them.

**Why it matters**: This is the most common production scaling bottleneck that beginners hit. A Node.js app with 10 instances each opening 20 connections suddenly has 200 connections — and Postgres struggles past 200–300. PgBouncer solves this without changing your application code.

**How it works**:

```ini
# pgbouncer.ini
[databases]
mydb = host=127.0.0.1 port=5432 dbname=mydb

[pgbouncer]
listen_port = 6432
listen_addr = 0.0.0.0
auth_type = md5
auth_file = /etc/pgbouncer/userlist.txt
pool_mode = transaction    # session | transaction | statement

# Pool sizing
default_pool_size = 20     # real Postgres connections per database/user pair
max_client_conn = 1000     # application connections PgBouncer accepts

# Transaction mode: connection returned to pool after each transaction (most efficient)
# Session mode: connection held for the entire client session (use if you rely on session state)
```

```bash
# Run PgBouncer with Docker
docker run -d \
  --name pgbouncer \
  -e DATABASE_URL=postgres://user:pass@postgres:5432/mydb \
  -e POOL_MODE=transaction \
  -e MAX_CLIENT_CONN=1000 \
  -e DEFAULT_POOL_SIZE=20 \
  -p 6432:5432 \
  edoburu/pgbouncer
```

```sql
-- Monitor PgBouncer from the admin console
SHOW POOLS;    -- current pool state
SHOW STATS;    -- requests per second, wait time
SHOW CLIENTS;  -- connected application clients
```

**Common pitfalls**:
- Using `transaction` pool mode when your app uses prepared statements or advisory locks — these require session-level state. Use `session` mode for those, or avoid them when using transaction-mode pooling.
- Setting `max_client_conn` too high — this is the number of connections PgBouncer accepts; it doesn't limit Postgres connections (that's `default_pool_size`). Setting it to 10,000 won't hurt PgBouncer but won't help Postgres.
- Not deploying a connection pooler at all — any application with more than ~50 concurrent workers that each hold a connection needs a pooler. This is not optional at scale.

---
#### ✏️ Exercises

1. Run PgBouncer in Docker in front of your local Postgres. Connect your application through port 6432 instead of 5432. Verify it works transparently.
2. Use `pgBench` to simulate 200 concurrent connections: once directly to Postgres, once through PgBouncer with `default_pool_size = 10`. Compare throughput (TPS) and latency.
3. Try to use `LISTEN`/`NOTIFY` through PgBouncer in transaction pool mode. Observe it doesn't work. Research why and what you'd need to do to handle it (hint: direct connection or session mode).

---

### 🔴 Vacuuming & Bloat

**What it is**: Postgres uses MVCC (Multi-Version Concurrency Control) — rather than updating rows in place, it writes new versions and marks old ones as "dead." Dead tuples accumulate and bloat tables. `VACUUM` reclaims space from dead tuples. `AUTOVACUUM` runs this automatically, but it needs tuning in high-write systems.

**Why it matters**: Neglected vacuuming leads to table bloat (tables physically larger than they need to be), index bloat, and eventually `transaction ID wraparound` — a catastrophic condition where Postgres will refuse new writes to prevent data corruption.

**How it works**:

```sql
-- Check table bloat and dead tuple count
SELECT
    schemaname,
    relname AS table,
    n_live_tup,
    n_dead_tup,
    ROUND(n_dead_tup::NUMERIC / NULLIF(n_live_tup + n_dead_tup, 0) * 100, 1) AS dead_pct,
    last_autovacuum,
    last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;

-- Manually vacuum a table (non-blocking, skips locked rows)
VACUUM orders;

-- VACUUM ANALYZE — also updates statistics for the query planner
VACUUM ANALYZE orders;

-- VACUUM FULL — rewrites the table, reclaims space back to OS (LOCKS TABLE!)
-- Only use in maintenance windows
VACUUM FULL orders;

-- Check transaction ID age (approaching 2B = danger zone)
SELECT datname, age(datfrozenxid) AS xid_age
FROM pg_database
ORDER BY age(datfrozenxid) DESC;
-- If xid_age approaches 2,000,000,000, VACUUM FREEZE before the server shuts down

-- Autovacuum tuning (per-table override for high-write tables)
ALTER TABLE high_write_table SET (
    autovacuum_vacuum_scale_factor = 0.01,   -- vacuum when 1% dead (default 20%)
    autovacuum_analyze_scale_factor = 0.005
);
```

**Common pitfalls**:
- Running `VACUUM FULL` on large tables in production without a maintenance window — it acquires an `ACCESS EXCLUSIVE` lock, making the table completely unavailable. Use `pg_repack` for a non-locking alternative.
- Ignoring autovacuum warnings in logs — if autovacuum is being cancelled repeatedly (due to lock conflicts or being too slow), the dead tuple count grows unchecked.
- Not monitoring transaction ID age — transaction ID wraparound is one of the few things that can force a Postgres server into "emergency shutdown" mode (refusing all connections). Monitor `xid_age` and alert at 1.5 billion.

---
#### ✏️ Exercises

1. Simulate bloat: create a table with 1 million rows, delete 500,000 rows, and check `pg_stat_user_tables` for dead tuple count. Run `VACUUM` and check again. Observe dead tuples return to 0.
2. Compare `VACUUM` vs. `VACUUM FULL`: after heavy deletes, run `\dt+` to see table size. Run `VACUUM` — size stays large (space is reusable but not returned to OS). Run `VACUUM FULL` — size drops. Understand the locking tradeoff.
3. Set autovacuum parameters to be more aggressive on a test table. Generate a write-heavy workload with `pgBench`. Monitor `pg_stat_user_tables` to verify autovacuum runs more frequently.

---

## Section 5 — Popular Libraries & Ecosystem

### Client Drivers (Connecting from Application Code)

| Language | Library | Example |
|---|---|---|
| Python | `psycopg3` (newest) or `psycopg2` | `conn = psycopg.connect("dbname=mydb"); cur.execute("SELECT %s", [val])` |
| Java | `JDBC` (`org.postgresql:postgresql`) | `DriverManager.getConnection("jdbc:postgresql://host/db", user, pass)` |
| Node.js | `pg` (node-postgres) | `const { rows } = await pool.query('SELECT $1::text', ['hello'])` |
| Go | `pgx` | `conn, _ := pgx.Connect(ctx, "postgres://user:pass@host/db")` |
| Rust | `tokio-postgres` | `client.query("SELECT $1::TEXT", &[&"hello"]).await?` |

Always use parameterized queries (`$1`, `?`, etc.) — never string-format user input into SQL.

### ORMs & Query Builders

```python
# SQLAlchemy (Python) — most powerful Python ORM; supports raw SQL too
from sqlalchemy import create_engine, text
engine = create_engine("postgresql+psycopg://user:pass@localhost/db")
with engine.connect() as conn:
    rows = conn.execute(text("SELECT * FROM products WHERE price > :min"), {"min": 50})
```

| Tool | Language | When to use |
|---|---|---|
| **SQLAlchemy** | Python | Full-featured ORM + core expression API; use Core for complex queries |
| **Prisma** | Node.js/TypeScript | Excellent DX with type-safe queries; good for greenfield TS projects |
| **JOOQ** | Java | Type-safe SQL DSL for Java; generates classes from your schema; my preference over Hibernate for complex queries |
| **Hibernate/JPA** | Java | Standard Java ORM; ubiquitous in Spring Boot; good for CRUD, awkward for complex SQL |
| **GORM** | Go | Simple ORM for Go; good for CRUD, falls back to raw SQL for anything complex |

### Migration Tools

| Tool | Language | Style |
|---|---|---|
| **Flyway** | Java CLI (works for any language) | SQL files with version numbers — simple and explicit |
| **Liquibase** | Java CLI (works for any language) | XML/YAML/SQL — more features, more complexity |
| **Alembic** | Python (SQLAlchemy-based) | Python migration scripts — great for Python projects |
| **golang-migrate** | Go / CLI | Simple versioned SQL files, multi-database support |

### Observability & Admin

| Tool | What it does |
|---|---|
| **pgAdmin 4** | Full-featured web-based admin UI — included with Postgres |
| **pg_stat_statements** | Built-in extension that tracks query statistics (total calls, total time, rows) — enable it on every production instance |
| **pgBadger** | Log analyzer that produces HTML reports from Postgres slow query logs |
| **Prometheus postgres_exporter** | Exports Postgres metrics for Prometheus/Grafana dashboards |
| **pg_repack** | Non-locking table and index rebuild (alternative to `VACUUM FULL`) |

---

## Section 6 — Project Ideas

### 1. [Small] SQL Analytics Workbench on Pagila

**Timeline**: 1–2 weeks

Use the pagila sample database to answer 20 real business questions purely with SQL. This is the best way to develop query fluency fast — the data is already there, the schema is realistic, and the questions force you to use different SQL features.

**Features**:
- 20 SQL queries covering: basic filtering, joins, aggregations, subqueries, CTEs, and window functions
- Markdown document with each question, your query, and the result
- At least 3 queries that use window functions
- EXPLAIN ANALYZE output for each query with a note on index usage

**Concepts practiced**: All Basics and Foundational concepts, window functions, query optimization
**Stack**: Postgres 17 + pagila, any SQL client

---

### 2. [Medium] E-Commerce Backend Database

**Timeline**: 3–5 weeks

Design and implement the full database layer for an e-commerce platform from scratch. Focus on schema correctness, migration discipline, and query performance.

**Features**:
- Full normalized schema: users, products, categories, orders, order_items, payments, reviews
- 10+ Flyway migration scripts building the schema incrementally
- JSONB `attributes` column on products with GIN index (size, color, specs vary by category)
- Indexes justified by `EXPLAIN ANALYZE` output
- Stored procedures or functions for: placing an order, applying a discount, computing category stats
- `pg_stat_statements` enabled; slow query log configured; report of top-10 slowest queries

**Concepts practiced**: Schema design, JSONB, indexes, transactions, migrations, query optimization
**Stack**: Postgres 17, Flyway, psql + any GUI client, optional: connect from a simple API in any language

---

### 3. [Stretch] High-Availability Event Analytics Platform

**Timeline**: Open-ended (6–10 weeks)

Build a production-grade Postgres setup for ingesting and querying time-series event data at scale — partitioned tables, replication, connection pooling, and full observability.

**Features**:
- `events` table partitioned by month with automatic partition creation (via a scheduled function or pg_cron)
- Streaming replication primary+replica setup (Docker Compose or cloud managed)
- PgBouncer in transaction mode in front of Postgres
- Materialized views refreshed on a schedule for pre-aggregated dashboards
- JSONB payload column with GIN index; `pg_trgm` for full-text search on event descriptions
- `pg_stat_statements` + Prometheus exporter + Grafana dashboard showing query throughput, p99 latency, replication lag
- Backup/restore drill with `pg_dump` / `pg_restore`; documented RTO/RPO targets
- Autovacuum tuned for high-insert workload; bloat monitoring query scheduled as a cron job
- Load test with `pgBench` at 100 concurrent connections through PgBouncer; documented TPS and latency

**Concepts practiced**: Everything — partitioning, replication, connection pooling, vacuuming, JSONB, observability
**Stack**: Postgres 17, PgBouncer, Prometheus + Grafana, Docker Compose, pgBench

---

## Section 7 — What's Next

You've covered PostgreSQL thoroughly — from CRUD and schema design through indexing, query optimization, window functions, JSONB, partitioning, replication, and production operations. Here's the horizon:

### Adjacent Technologies to Explore

- **TimescaleDB** — a Postgres extension that turns Postgres into a high-performance time-series database with automatic partitioning, continuous aggregates, and compression. Your Postgres knowledge transfers completely.
- **Redis** — for caching query results and session storage, reducing load on Postgres. Understanding when to cache vs. when to let Postgres handle it is a critical architectural skill.
- **Kafka / change data capture (Debezium)** — Debezium streams Postgres WAL changes to Kafka, enabling event-driven architectures. Built on logical replication, which you now understand.

### Advanced PostgreSQL Topics (Not Covered Here)

- **Full-Text Search (`tsvector`/`tsquery`)** — Postgres's built-in FTS is surprisingly capable: stemming, ranking, phrase search, weighted fields. A full guide of its own.
- **Stored Procedures & PL/pgSQL** — Writing logic inside the database (triggers, complex stored procedures) using Postgres's built-in procedural language.
- **Citus / horizontal sharding** — When a single Postgres instance isn't enough. Citus (now part of Azure) distributes Postgres across multiple nodes. Built on Postgres, so your knowledge transfers.

### Community Resources

- **PostgreSQL Mailing Lists (postgresql.org/list)** — The `pgsql-general` and `pgsql-performance` lists are where Postgres core developers and experts answer questions. The archives are a goldmine.
- **Planet PostgreSQL (planet.postgresql.org)** — Aggregator of PostgreSQL community blogs. Best way to stay current on new features, real-world case studies, and release notes.

---

## Section 8 — Resources

### Official Docs

- **PostgreSQL Documentation (postgresql.org/docs/17/)** — The gold standard of database documentation. Exhaustive, accurate, and actually readable. The chapters on "The SQL Language" and "Server Administration" are essential reading.
- **PostgreSQL Wiki (wiki.postgresql.org)** — Community-maintained guides on performance tuning, don'ts, lock types, and common patterns. The "Slow Query Questions" page alone is worth bookmarking.

### Books

- **"PostgreSQL: Up and Running" — Regina Obe & Leo Hsu (O'Reilly)** — The best beginner-to-intermediate book. Covers the full stack from installation to PostGIS. Updated for recent versions.
- **"The Art of PostgreSQL" — Dimitri Fontaine** — Focused on writing better SQL — window functions, CTEs, aggregations, and using Postgres features most developers ignore. Intermediate level.
- **"PostgreSQL 14 Internals" — Egor Rogov** — Free online (postgrespro.com/community/books). Deep dive into MVCC, WAL, buffer cache, and query execution. For when you want to understand *why* the database does what it does.

### Online Courses

- **"Learn PostgreSQL" (Udemy, Piotr Kononow)** — Good beginner video course covering the fundamentals through intermediate topics. Well-paced.
- **pgExercises (pgexercises.com)** — Free, browser-based SQL exercises against a sample database. Tiered by difficulty. I'd do all of them alongside Weeks 1–4 of this guide.

### Blogs / Sites

- **pganalyze.com/blog** — The best technical blog on Postgres performance. Articles on EXPLAIN plans, autovacuum tuning, index types, and query optimization are consistently excellent.
- **Cybertec (cybertec-postgresql.com/en/blog)** — Deep technical articles from a Postgres consulting firm. Strong on internals, replication, and performance.
- **Postgres Weekly (postgresweekly.com)** — Newsletter. Weekly digest of Postgres articles, releases, and tools. Subscribe on day one.

### YouTube / Video

- **"Hussein Nasser" (YouTube)** — Strong PostgreSQL content: explains indexes, MVCC, vacuum, and connection pooling clearly with diagrams. His "Postgres Internals" videos are particularly good.
- **"Citus Data / Microsoft" (YouTube, "Citus Con" talks)** — Conference talks from Citus Con (Postgres conference). Mix of beginner-friendly and deep technical content.

### Community

- **r/PostgreSQL (Reddit)** — Active community. Good for "is this approach sane?" questions. Experts lurk there.
- **Postgres Slack (postgresteam.slack.com)** — Invite at postgresql.slack.com. Active channels for general questions, performance, and specific extensions.
- **Stack Overflow [postgresql] tag** — Over 100,000 answered questions. Search before asking anywhere else.
