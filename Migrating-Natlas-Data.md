# SQL Data
If you're using sqlite (the default option), you can backup the database by simply creating a copy of `metadata.db`. Alternatively, if you only want the scope and blacklist, you can use the builtin admin export functions for scope (`GET /admin/export/scope`) and blacklist (`GET /admin/export/blacklist`) to store them in a way that can be easily imported to another instance.

If you're using another type of SQL backend, please consult the corresponding documentation for backing up data from those services.

# Elastic Data
Elastic snapshots can be taken using the provided `natlas-server/elastic-snapshot.py` script. Before you can use elastic's snapshot utility, you need to set `path.repo` in `elasticsearch.yml` (default location `/etc/elasticsearch/`).

### Example modification to elasticsearch.yml
```
# ----------------------------------- Paths ------------------------------------
#
# Path to directory where to store the data (separate multiple locations by comma):
#
path.data: /var/lib/elasticsearch
#
# Path to log files:
#
path.logs: /var/log/elasticsearch
#
# Path to repos:
#
path.repo: /tmp/natlas
#
```

### Arguments
- `-r`, `--repo` - Name of the repository to store snapshots in. default=`natlas_backups`
- `-s`, `--snapshot` - Name of the snapshot. Default=`snapshot-datetime.utcnow()`
- `-e`, `--elastic` - URL to the elastic cluster. Default=`http://localhost:9200`
- `-l`, `--location` - Path matching a path defined in `elasticsearch.yml`'s `path.repo` variable. This is only used when creating a new repository. Default=`/tmp/natlas`

**Mutually Exclusive:**
- `--list` - List repositories and their snapshots
- `--create` - Create a snapshot
- `--restore` - Restore a snapshot