### Basic ones

| Code | Description |
| ---- | ----------- |
| `mysql --user=my_username --password=my_password` | Login |

### Into mysql
| Code | Description |
| ---- | ----------- |
| `show databases;` | List all databases |
| `use db_name;` | Access to a DB |

### Others
| Code | Description |
| ---- | ----------- |
| `mysqldump --user=my_username --password=my_pass db_name --opt \| gzip > backup.gz` | Generate zipped backup |