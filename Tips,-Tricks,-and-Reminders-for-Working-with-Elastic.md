These are just notes on how to do various elasticsearch operations that are useful for upgrading indexes and maintaining old data.

### If You've Run Out Of Disk Space

If you've run out of disk space and are getting errors like `FORBIDDEN/12/index read-only / allow delete (api)]` then you'll need to free up some disk space or otherwise migrate your elastic data directory to a bigger volume, and then reset the `read_only_allow_delete` setting.

```
PUT /_settings
{
  "index.blocks.read_only_allow_delete": null
}
```

### Reindex from one index to another
```
curl -XPOST localhost:9200/_reindex?wait_for_completion=true -H 'Content-Type: application/json' -d '
{"source":{"index":"nmap_history_v1"},"dest":{"index":"nmap_history_v2"}}'
```

### Remove old alias and point to new version
```
curl -XPOST localhost:9200/_aliases -H 'Content-Type: application/json' -d '
{
    "actions": [
        { "remove": {"alias": "nmap", "index": "nmap_v1"}},
        { "add": {"alias": "nmap", "index": "nmap_v2"}},
        { "remove": {"alias": "nmap_history", "index": "nmap_history_v1"}},
        { "add": {"alias": "nmap_history", "index": "nmap_history_v2"}}
    ]
}'
```

### Add is_up=true to all fields that didn't already have is_up (legacy data)
```
curl -X POST "http://localhost:9200/nmap/_doc/_update_by_query?conflicts=proceed" -H 'Content-Type: application/json' -d'
{   "script": {"inline": "ctx._source.is_up=\"true\"", "lang": "painless"},
    "query": { "bool": { "must_not": {"exists": {"field": "is_up"}}}}
}'
```

### Creating new index with mapping
```
curl -XPUT localhost:9200/nmap_v3 -H 'Content-Type: application/json' -d'
{
    "mappings":{"_doc":{"properties":{
        "ctime":{"type":"date"}, 
        "ip":{"type":"ip"}, 
        "scan_id":{"type":"keyword"}, 
        "is_up": {"type": "boolean"},
        "port_count": {"type": "integer"}
    }}}
}
'
```

### Add an explicit mapping for a field to existing indexes
```
curl -X PUT "localhost:9200/nmap,nmap_history/_mapping/_doc" -H 'Content-Type: application/json' -d'
{
     "properties": {
         "port_count": {
             "type": "integer"
         }
     }
}'
```

### Increase the number of fields allowed in an index
This may be useful if you have a known number of fields to expect in your structured data. However, if you're continually running into this problem, then you need to think of a better way to structure your data so that you're not creating tons of new fields.
```
curl -X PUT "http://localhost:9200/nmap,nmap_history/_settings" -H 'Content-Type: application/json' -d'
{
    "index.mapping.total_fields.limit": 2000
}'
```