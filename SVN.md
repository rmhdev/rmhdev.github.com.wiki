### Basic ones

| Code | Description |
| ---- | ----------- |
| `svn status` | Status of your copy of the repository |
| `svn info` | Basic information of the repository |

### Checking out projects
| Code | Description |
| ---- | ----------- |
| `svn checkout http://svn.example.com/project` | Check out |


### Ignoring files, folders

| Code | Description |
| ---- | ----------- |
| `svn propset svn:ignore "*" cache/` | Ignore all contents of a folder |
| `svn propset svn:ignore "file.txt" cache/` | Ignore a file |

### Externals
| Code | Description |
| ---- | ----------- |
| `svn propset svn:externals 'symfony http://svn.symfony-project.com/branches/1.4/' lib/vendor` | Add symfony 1.4 external to lib/vendor folder |
