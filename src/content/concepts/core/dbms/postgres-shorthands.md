---
title: Postgres shorthand commands
tags: [dbms, sql]
---

These are meta-commands that act as shortcuts in `psql`. These are built-in commands starting with a backslash `\` that are processed directly by the PostgreSQL client `psql` rather than sent to the server as SQL statements. Unlike SQL statements, these meta-commands do not end with a semicolon `;`

**Contents**:

- [Connection operations](#connection-operations)
- [Databases and Users](#databases-and-users)
- [Relations](#relations)
- [Output Options](#output-options)
- [Miscellaneous](#miscellaneous)
- [Exploring more commands](#exploring-more-commands)

## Connection operations

**Connecting to a DB via `psql` from your shell**:

- Use the flags `-U` for specifying user, `-d` for specifying database, `-h` for specifying host (default being `localhost`) and `-p` for specifying port (default being `5432`). So the generalized command becomes: `psql -U user_name -d db_name -h localhost -p 5432`

  ```txt
  $ psql -U client_user -d my_db
  Password for user client_user:
  psql (19.0 (Ubuntu 19.0-2.pgdg26.04+1))
  Type "help" for help.

  my_db=>
  ```

- If no username is specified, `psql` defaults to your Linux username. So, since my Linux machine's current username is `kumar`, the default username assumed is also `kumar`. Moreover, `psql` treats the first non-option argument as the database name by default. So when connecting to database `my_db` (and my Linux hostname is same as my PostgreSQL username), I can simply provide just the database name without even writing the `-d` flag

  ```txt
  $ psql my_db
  Password for user kumar:
  psql (19.0 (Ubuntu 19.0-2.pgdg26.04+1))
  Type "help" for help.

  my_db=#
  ```

  Note how the SQL prompts are different for normal user (`my_db=>`) versus a SuperUser (`my_db=#`)

**Show current connection's details**: `\conninfo`

```txt
my_db=# \conninfo
           Connection Information
      Parameter       |        Value
----------------------+---------------------
 Database             | my_db
 Client User          | kumar
 Socket Directory     | /var/run/postgresql
 Server Port          | 5432
 Options              |
 Protocol Version     | 3.0
 Password Used        | true
 GSSAPI Authenticated | false
 Backend PID          | 91780
 SSL Connection       | false
 Superuser            | on
 Hot Standby          | off
(12 rows)

my_db=# SELECT current_database(), current_user, session_user;
 current_database | current_user | session_user
------------------+--------------+--------------
 my_db            | kumar        | kumar
(1 row)

my_db=# SELECT version();
                                                           version
------------------------------------------------------------------------------------------------------------------------------
 PostgreSQL 19.0 (Ubuntu 19.0-2.pgdg26.04+1) on x86_64-pc-linux-gnu, compiled by gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0, 64-bit
(1 row)
```

**Connect to another DB from within `psql`**: Use `\connect` or `\c` and specify database name

```txt
my_db=# \connect postgres
You are now connected to database "postgres" as user "kumar".
```

We can also specify user, host, port as follows:

```txt
postgres=# \c my_db client_user localhost 5432
Password for user client_user:
SSL connection (protocol: TLSv1.3, cipher: TLS_AES_256_GCM_SHA384, compression: off, ALPN: postgresql)
You are now connected to database "my_db" as user "client_user" on host "localhost" (address "127.0.0.1") at port "5432".
my_db=>
```

---

## Databases and Users

**Show all Users**: `\du`

```txt
my_db=# \du
                              List of roles
  Role name  |                         Attributes
-------------+------------------------------------------------------------
 client_user |
 kumar       | Superuser, Create role, Create DB
 postgres    | Superuser, Create role, Create DB, Replication, Bypass RLS
```

**List all Databases**: `\l` or `\l+` for extra info

```txt
my_db=# \l
                                                     List of databases
   Name    |  Owner   | Encoding | Locale Provider |   Collate   |    Ctype    | Locale | ICU Rules |   Access privileges
-----------+----------+----------+-----------------+-------------+-------------+--------+-----------+-----------------------
 my_db     | kumar    | UTF8     | libc            | en_US.UTF-8 | en_US.UTF-8 |        |           |
 postgres  | postgres | UTF8     | libc            | en_US.UTF-8 | en_US.UTF-8 |        |           |
 template0 | postgres | UTF8     | libc            | en_US.UTF-8 | en_US.UTF-8 |        |           | =c/postgres          +
           |          |          |                 |             |             |        |           | postgres=CTc/postgres
 template1 | postgres | UTF8     | libc            | en_US.UTF-8 | en_US.UTF-8 |        |           | =c/postgres          +
           |          |          |                 |             |             |        |           | postgres=CTc/postgres
(4 rows)

my_db=# \l+
                                                                                       List of databases
   Name    |  Owner   | Encoding | Locale Provider |   Collate   |    Ctype    | Locale | ICU Rules |   Access privileges   |  Size   | Tablespace |                Description
-----------+----------+----------+-----------------+-------------+-------------+--------+-----------+-----------------------+---------+------------+--------------------------------------------
 my_db     | kumar    | UTF8     | libc            | en_US.UTF-8 | en_US.UTF-8 |        |           |                       | 7887 kB | pg_default |
 postgres  | postgres | UTF8     | libc            | en_US.UTF-8 | en_US.UTF-8 |        |           |                       | 7887 kB | pg_default | default administrative connection database
 template0 | postgres | UTF8     | libc            | en_US.UTF-8 | en_US.UTF-8 |        |           | =c/postgres          +| 7751 kB | pg_default | unmodifiable empty database
           |          |          |                 |             |             |        |           | postgres=CTc/postgres |         |            |
 template1 | postgres | UTF8     | libc            | en_US.UTF-8 | en_US.UTF-8 |        |           | =c/postgres          +| 7887 kB | pg_default | default template for new databases
           |          |          |                 |             |             |        |           | postgres=CTc/postgres |         |            |
(4 rows)
```

## Relations

**Show all Relations** (includes tables as well as sequences): `\d`

```txt
my_db=# \d
               List of relations
 Schema |       Name        |   Type   | Owner
--------+-------------------+----------+-------
 public | posts             | table    | kumar
 public | posts_post_id_seq | sequence | kumar
 public | users             | table    | kumar
 public | users_user_id_seq | sequence | kumar
(4 rows)
```

**Show all Tables**: `\dt`. It shows only for `public` schema by default. Use `\dt *.*` to view tables for all schema:

```txt
my_db=# \dt
         List of tables
 Schema | Name  | Type  | Owner
--------+-------+-------+-------
 public | posts | table | kumar
 public | users | table | kumar
(2 rows)
```

**Describe table structure**: `\d table_name` or `\d+ table_name` for extra info

```txt
my_db=# \d posts
                                          Table "public.posts"
    Column    |           Type           | Collation | Nullable |                Default
--------------+--------------------------+-----------+----------+----------------------------------------
 post_id      | integer                  |           | not null | nextval('posts_post_id_seq'::regclass)
 user_id      | integer                  |           | not null |
 title        | character varying(150)   |           | not null |
 slug         | character varying(150)   |           | not null |
 content      | text                     |           | not null |
 published    | boolean                  |           |          | false
 views        | integer                  |           |          | 0
 published_at | timestamp with time zone |           |          |
Indexes:
    "posts_pkey" PRIMARY KEY, btree (post_id)
    "idx_posts_published_views" btree (published, views DESC)
    "idx_posts_user_id" btree (user_id)
    "posts_slug_key" UNIQUE CONSTRAINT, btree (slug)
Foreign-key constraints:
    "posts_user_id_fkey" FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE
Referenced by:
    TABLE "analytics.page_views" CONSTRAINT "page_views_post_id_fkey" FOREIGN KEY (post_id) REFERENCES posts(post_id) ON DELETE CASCADE
```

```txt
my_db=# \d+ posts
                                                                     Table "public.posts"
    Column    |           Type           | Collation | Nullable |                Default                 | Storage  | Compression | Stats target | Description
--------------+--------------------------+-----------+----------+----------------------------------------+----------+-------------+--------------+-------------
 post_id      | integer                  |           | not null | nextval('posts_post_id_seq'::regclass) | plain    |             |              |
 user_id      | integer                  |           | not null |                                        | plain    |             |              |
 title        | character varying(150)   |           | not null |                                        | extended |             |              |
 slug         | character varying(150)   |           | not null |                                        | extended |             |              |
 content      | text                     |           | not null |                                        | extended |             |              |
 published    | boolean                  |           |          | false                                  | plain    |             |              |
 views        | integer                  |           |          | 0                                      | plain    |             |              |
 published_at | timestamp with time zone |           |          |                                        | plain    |             |              |
Indexes:
    "posts_pkey" PRIMARY KEY, btree (post_id)
    "idx_posts_published_views" btree (published, views DESC)
    "idx_posts_user_id" btree (user_id)
    "posts_slug_key" UNIQUE CONSTRAINT, btree (slug)
Foreign-key constraints:
    "posts_user_id_fkey" FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE
Referenced by:
    TABLE "analytics.page_views" CONSTRAINT "page_views_post_id_fkey" FOREIGN KEY (post_id) REFERENCES posts(post_id) ON DELETE CASCADE
Not-null constraints:
    "posts_post_id_not_null" NOT NULL "post_id"
    "posts_user_id_not_null" NOT NULL "user_id"
    "posts_title_not_null" NOT NULL "title"
    "posts_slug_not_null" NOT NULL "slug"
    "posts_content_not_null" NOT NULL "content"
Access method: heap
```

**Show all Schemas**: `\dn`

```txt
my_db=# \dn
        List of schemas
   Name    |       Owner
-----------+-------------------
 analytics | kumar
 public    | pg_database_owner
```

**Show all indexes**: `\di`. It shows only for `public` schemas by default. Use `\di *.*` to view indexes for all schemas:

```txt
my_db=# \di
                      List of indexes
 Schema |           Name            | Type  | Owner | Table
--------+---------------------------+-------+-------+-------
 public | idx_posts_published_views | index | kumar | posts
 public | idx_posts_user_id         | index | kumar | posts
 public | posts_pkey                | index | kumar | posts
 public | posts_slug_key            | index | kumar | posts
 public | users_email_key           | index | kumar | users
 public | users_pkey                | index | kumar | users
 public | users_username_key        | index | kumar | users
(7 rows)
```

---

## Output Options

**Toggle Expanded output**: `\x`. The example below shows before and after:

```txt
my_db=# SELECT * FROM posts LIMIT 2;
 post_id | user_id |              title               |               slug               |                                                         content                                                          | published | views |          published_at
---------+---------+----------------------------------+----------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------+-------+---------------------------------
       1 |       1 | Mastering psql Meta-Commands     | mastering-psql-meta-commands     | Meta-commands in psql start with a backslash and are evaluated by the client directly without sending SQL to the server. | t         |  1420 | 2026-11-28 15:35:45.75907+05:30
       2 |       1 | Understanding PostgreSQL Indexes | understanding-postgresql-indexes | B-tree indexes are the default in Postgres, but GIN, GiST, and BRIN indexes solve specialized workload challenges.       | t         |   980 | 2026-12-01 15:35:45.75907+05:30
(2 rows)

my_db=# \x
Expanded display is on.
my_db=# SELECT * FROM posts LIMIT 2;
-[ RECORD 1 ]+-------------------------------------------------------------------------------------------------------------------------
post_id      | 1
user_id      | 1
title        | Mastering psql Meta-Commands
slug         | mastering-psql-meta-commands
content      | Meta-commands in psql start with a backslash and are evaluated by the client directly without sending SQL to the server.
published    | t
views        | 1420
published_at | 2026-11-28 15:35:45.75907+05:30
-[ RECORD 2 ]+-------------------------------------------------------------------------------------------------------------------------
post_id      | 2
user_id      | 1
title        | Understanding PostgreSQL Indexes
slug         | understanding-postgresql-indexes
content      | B-tree indexes are the default in Postgres, but GIN, GiST, and BRIN indexes solve specialized workload challenges.
published    | t
views        | 980
published_at | 2026-12-01 15:35:45.75907+05:30

my_db=# \x
Expanded display is off.
```

**Toggle measuring query execution time**: `\timing`. The example below shows before and after:

```txt
my_db=# SELECT post_id, COUNT(*) FROM analytics.page_views GROUP BY post_id;
 post_id | count
---------+-------
       1 | 16790
       3 | 16617
       2 | 16593
(3 rows)

my_db=# \timing
Timing is on.
my_db=# SELECT post_id, COUNT(*) FROM analytics.page_views GROUP BY post_id;
 post_id | count
---------+-------
       1 | 16790
       3 | 16617
       2 | 16593
(3 rows)

Time: 15.527 ms
my_db=# \timing
Timing is off.
```

**Send query output to a file or pipe**: `\o filepath` to write (overwrites existing content), `\o >> filepath` to append or `\o | command` to pipe output to another command

```txt
my_db=# \o /tmp/published_posts.txt
my_db=# SELECT post_id, title, views FROM posts WHERE published = true ORDER BY post_id;
my_db=# \o
my_db=# \! cat /tmp/published_posts.txt
 post_id |              title               | views
---------+----------------------------------+-------
       1 | Mastering psql Meta-Commands     |  1420
       2 | Understanding PostgreSQL Indexes |   980
       3 | Zero-Downtime Schema Migrations  |  2150
(3 rows)

my_db=# \q

$ cat /tmp/published_posts.txt
 post_id |              title               | views
---------+----------------------------------+-------
       1 | Mastering psql Meta-Commands     |  1420
       2 | Understanding PostgreSQL Indexes |   980
       3 | Zero-Downtime Schema Migrations  |  2150
(3 rows)
```

**Execute commands from a file**: `\i filepath`. In the example below, we have written our SQL commands in the `/tmp/top_posts.sql` file and provided it to `psql` to run

```txt
$ cat /tmp/top_posts.sql
SELECT post_id, title, views
FROM posts
WHERE published = true
ORDER BY views DESC;

$ psql my_db
Password for user kumar:
psql (19.0 (Ubuntu 19.0-2.pgdg26.04+1))
Type "help" for help.

my_db=# \i /tmp/top_posts.sql
 post_id |              title               | views
---------+----------------------------------+-------
       3 | Zero-Downtime Schema Migrations  |  2150
       1 | Mastering psql Meta-Commands     |  1420
       2 | Understanding PostgreSQL Indexes |   980
(3 rows)
```

Unless `ON_ERROR_STOP` is set to `on`, `psql` continues executing remaining statements in the file even if an earlier statement fails. It is great for repeatable workflows like seeding test data, running schema changes, or splitting long SQL scripts into smaller modules that include one another.

**Using input and output together with `psql`**: Because `\i` runs any `psql` meta-command inside a script file, a script itself can switch `\o` to a report file and reset `\o` back to `stdout` at the end. This is handy for generating repeatable reports from the command line without leaving output redirected in your session.

## Miscellaneous

**Change password**: use just `\password` to change current user's password or `\password username` for changing specific user's password

```txt
postgres=# \password postgres
Enter new password for user "postgres":
Enter it again:
postgres=#
```

Here's a few more:

- Open the current query buffer in your `EDITOR` to edit (useful for multi-line queries): `\e`
- Exit out of `psql`: `exit` or `\q` or press `Ctrl d`
- Run a shell command from inside `psql`: `\! command` such as `\! cat /tmp/published_posts.txt`

## Exploring more commands

You don't have to memorize every flag or command in `psql`:

- Use `\?` to list `psql` backslash meta-commands and client options
- Use `\help` (or `\h`) to list SQL commands, or `\help COMMAND` to view syntax for a specific SQL statement such as `\help ALTER TABLE`, `\h SELECT`

<details>
<summary>Here's the output list of SQL commands shown by <code>\help</code></summary>

```txt
Available help:
  ABORT                            ALTER SEQUENCE                   CREATE AGGREGATE                 CREATE SUBSCRIPTION              DROP EXTENSION                   DROP TEXT SEARCH PARSER          REPACK
  ALTER AGGREGATE                  ALTER SERVER                     CREATE CAST                      CREATE TABLE                     DROP FOREIGN DATA WRAPPER        DROP TEXT SEARCH TEMPLATE        RESET
  ALTER COLLATION                  ALTER STATISTICS                 CREATE COLLATION                 CREATE TABLE AS                  DROP FOREIGN TABLE               DROP TRANSFORM                   REVOKE
  ALTER CONVERSION                 ALTER SUBSCRIPTION               CREATE CONVERSION                CREATE TABLESPACE                DROP FUNCTION                    DROP TRIGGER                     ROLLBACK
  ALTER DATABASE                   ALTER SYSTEM                     CREATE DATABASE                  CREATE TEXT SEARCH CONFIGURATION DROP GROUP                       DROP TYPE                        ROLLBACK PREPARED
  ALTER DEFAULT PRIVILEGES         ALTER TABLE                      CREATE DOMAIN                    CREATE TEXT SEARCH DICTIONARY    DROP INDEX                       DROP USER                        ROLLBACK TO SAVEPOINT
  ALTER DOMAIN                     ALTER TABLESPACE                 CREATE EVENT TRIGGER             CREATE TEXT SEARCH PARSER        DROP LANGUAGE                    DROP USER MAPPING                SAVEPOINT
  ALTER EVENT TRIGGER              ALTER TEXT SEARCH CONFIGURATION  CREATE EXTENSION                 CREATE TEXT SEARCH TEMPLATE      DROP MATERIALIZED VIEW           DROP VIEW                        SECURITY LABEL
  ALTER EXTENSION                  ALTER TEXT SEARCH DICTIONARY     CREATE FOREIGN DATA WRAPPER      CREATE TRANSFORM                 DROP OPERATOR                    END                              SELECT
  ALTER FOREIGN DATA WRAPPER       ALTER TEXT SEARCH PARSER         CREATE FOREIGN TABLE             CREATE TRIGGER                   DROP OPERATOR CLASS              EXECUTE                          SELECT INTO
  ALTER FOREIGN TABLE              ALTER TEXT SEARCH TEMPLATE       CREATE FUNCTION                  CREATE TYPE                      DROP OPERATOR FAMILY             EXPLAIN                          SET
  ALTER FUNCTION                   ALTER TRIGGER                    CREATE GROUP                     CREATE USER                      DROP OWNED                       FETCH                            SET CONSTRAINTS
  ALTER GROUP                      ALTER TYPE                       CREATE INDEX                     CREATE USER MAPPING              DROP POLICY                      GRANT                            SET ROLE
  ALTER INDEX                      ALTER USER                       CREATE LANGUAGE                  CREATE VIEW                      DROP PROCEDURE                   IMPORT FOREIGN SCHEMA            SET SESSION AUTHORIZATION
  ALTER LANGUAGE                   ALTER USER MAPPING               CREATE MATERIALIZED VIEW         DEALLOCATE                       DROP PUBLICATION                 INSERT                           SET TRANSACTION
  ALTER LARGE OBJECT               ALTER VIEW                       CREATE OPERATOR                  DECLARE                          DROP ROLE                        LISTEN                           SHOW
  ALTER MATERIALIZED VIEW          ANALYZE                          CREATE OPERATOR CLASS            DELETE                           DROP ROUTINE                     LOAD                             START TRANSACTION
  ALTER OPERATOR                   BEGIN                            CREATE OPERATOR FAMILY           DISCARD                          DROP RULE                        LOCK                             TABLE
  ALTER OPERATOR CLASS             CALL                             CREATE POLICY                    DO                               DROP SCHEMA                      MERGE                            TRUNCATE
  ALTER OPERATOR FAMILY            CHECKPOINT                       CREATE PROCEDURE                 DROP ACCESS METHOD               DROP SEQUENCE                    MOVE                             UNLISTEN
  ALTER POLICY                     CLOSE                            CREATE PUBLICATION               DROP AGGREGATE                   DROP SERVER                      NOTIFY                           UPDATE
  ALTER PROCEDURE                  CLUSTER                          CREATE ROLE                      DROP CAST                        DROP STATISTICS                  PREPARE                          VACUUM
  ALTER PUBLICATION                COMMENT                          CREATE RULE                      DROP COLLATION                   DROP SUBSCRIPTION                PREPARE TRANSACTION              VALUES
  ALTER ROLE                       COMMIT                           CREATE SCHEMA                    DROP CONVERSION                  DROP TABLE                       REASSIGN OWNED                   WAIT
  ALTER ROUTINE                    COMMIT PREPARED                  CREATE SEQUENCE                  DROP DATABASE                    DROP TABLESPACE                  REFRESH MATERIALIZED VIEW        WITH
  ALTER RULE                       COPY                             CREATE SERVER                    DROP DOMAIN                      DROP TEXT SEARCH CONFIGURATION   REINDEX
  ALTER SCHEMA                     CREATE ACCESS METHOD             CREATE STATISTICS                DROP EVENT TRIGGER               DROP TEXT SEARCH DICTIONARY      RELEASE SAVEPOINT
```

</details>
