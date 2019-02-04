Elastic snapshots can be taken using the provided `natlas-server/elastic-snapshot.py` script. Before you can use elastic's snapshot utility, you need to set `path.repo` in `/etc/elasticsearch/elasticsearch.yml`.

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

The `elastic-snapshot.py` tool will be updated to support restoring as well in the near future.

### Arguments
- `-r`, `--repo` - Name of the repository to store snapshots in. default=`natlas_backups`
- `-s`, `--snapshot` - Name of the snapshot. We automatically append `utcnow()` to the name. Default=`snapshot-`
- `-e`, `--elastic` - URL to the elastic cluster. Default=`http://localhost:9200`
- `-l`, `--location` - Path matching a path defined in `elasticsearch.yml`'s `path.repo` variable. Default=`/tmp/natlas`