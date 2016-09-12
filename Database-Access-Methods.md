# MySQL

- Pagaent > Putty > root@gabestah.com
- Connect via shell: `$ mysql`

## Reset `Library` Database

Connect to mysql with proper local `infile` security:

```
$ mysql --local-infile
```

Run the `setup-library.sql` script:

```mysql
mysql> source ~/scripts/mysql/setup-library.sql
```

## Queries

Query the `books` table:

```sql
mysql> SELECT * FROM books LIMIT(5);

+----+-------------------------+---------------------+----------------+
| id | title                   | author              | year_published |
+----+-------------------------+---------------------+----------------+
|  1 | In Search of Lost Time  | Marcel Proust       |           1913 |
|  2 | Ulysses                 | James Joyce         |           1922 |
|  3 | Don Quixote             | Miguel de Cervantes |           1605 |
|  4 | Moby Dick               | Herman Melville     |           1851 |
|  5 | Hamlet                  | William Shakespeare |           1601 |
+----+-------------------------+---------------------+----------------+

```

## Select Database

Connect to the `library` database.

```mysql
mysql> use library;
```

# PostgreSQL

- Pagaent > Putty > root@gabestah.com

## Switch to `postgres` User and Regenerate Database

```
$ su postgres
$ psql -d library -f ~/setup-library.sql
DROP TABLE
CREATE TABLE
COPY 1928
```

Login to `psql`:

```
$ psql
psql (9.3.10)
Type "help" for help.

postgres=#
```

Switch to `library` Database:

```
postgres=# \c library
You are now connected to database "library" as user "postgres".
```

Query `books` table:

```
library=# SELECT * FROM books LIMIT 3;
 id |          title          |       author        | year_published
----+-------------------------+---------------------+----------------
  1 | In Search of Lost Time  | Marcel Proust       |           1913
  2 | Ulysses                 | James Joyce         |           1922
  3 | Don Quixote             | Miguel de Cervantes |           1605
(3 rows)
```

## Oracle

- Open `Oracle SQL Developer` (`G:\Utilities\sqldeveloper\sqldeveloper.exe`)
- Connect to `AWS Oracle`

Query `books` table:

```sql
SELECT * FROM books
  ORDER BY id 
  FETCH FIRST 3 ROWS ONLY;
 id |          title          |       author        | year_published
1	In Search of Lost Time 	Marcel Proust 	1913
2	Ulysses	James Joyce	1922
3	Don Quixote	Miguel de Cervantes	1605
```

Documentation: [Connect to DB Instance Running Oracle](http://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToOracleInstance.html)

## IBM DB2

- Open `Data Studio 4.1.2 Client` IDE (`G:\Utilities\IBM\DS4.1.2\eclipse.exe -product com.ibm.datastudio.consolidated.product.ide`).
- Under `Administration Explorer` drill down to `All Databases > localhost > DB2 > library` (lowercase) and double-click to connect.

To browse data:

- Open `Tables` and right-click `LIBRARIAN.books` and select `Data > Browse`.

Performing `SQL` query:

- Right-click `library` database and select `Data > New SQL script` __OR__ go to `File > New > SQL Script`.

To view results, go to `Window > Show View > SQL Results` and click the `Results` tab at the bottom.