# mysql ref
Select and use database:
```sql
USE database_name;
```
Create database:
```sql
CREATE DATABASE your_database_name;
```
Create databse user:
```sql
CREATE USER 'username'@'localhost' IDENTIFIED BY 'deisred_password';
```

Grant privileges:
```sql
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, RELOAD, SHUTDOWN, PROCESS, FILE, REFERENCES, INDEX, ALTER, SHOW DATABASES, CREATE TEMPORARY TABLES, LOCK TABLES, REPLICATION SLAVE, REPLICATION CLIENT, CREATE VIEW, EVENT, TRIGGER, SHOW VIEW, CREATE ROUTINE, ALTER ROUTINE, CREATE USER, EXECUTE ON *.* TO 'dev'@'localhost' REQUIRE NONE WITH GRANT OPTION MAX_QUERIES_PER_HOUR 0 MAX_CONNECTIONS_PER_HOUR 0 MAX_UPDATES_PER_HOUR 0 MAX_USER_CONNECTIONS 0;
```

Create table:
```sql
CREATE TABLE IF NOT EXISTS desired_table_name (id INT AUTO_INCREMENT PRIMARY KEY, name varchar(255) NOT NULL, path TEXT);
```

Insert:
```sql
INSERT INTO test_table (column1, column2) VALUES ('value of column1', 'value of column2');
```