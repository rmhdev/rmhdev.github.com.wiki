### Basic ones

| Code | Description |
| ---- | ----------- |
| `mysql --user=my_username --password=my_password` | Login |

### Into mysql
| Code | Description |
| ---- | ----------- |
| `show databases;` | List all databases |
| `use [db_name];` | Access to a DB |
| `show tables;` | List all tables from current DB |
| `describe [table_name];` | To see database's field formats. |
| `show columns from [table_name];` | Information about the table |

**Create database**

```sql
CREATE DATABASE `my-db` CHARACTER SET utf8 COLLATE utf8_general_ci;
```

### Others

**Launch mysql**

```sh
mysqld_safe --port=8889 --socket=/tmp/mysql/mysql.sock --pid-file=/tmp/mysql/mysql.pid --log-error=mysql-log.log &
```

**Generate backup**

```sql
mysqldump --user=my_username --password=my_pass db_name --opt
```