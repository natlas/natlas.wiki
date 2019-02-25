These are just notes on how to do various elasticsearch operations that are useful for upgrading indexes and maintaining old data.

## Reindex nmap_history_v1 to nmap_history_v2
curl -XPOST localhost:9200/_reindex?wait_for_completion=true -H 'Content-Type: application/json' -d '
{"source":{"index":"nmap_history_v1"},"dest":{"index":"nmap_history_v2"}}'


## Reindex nmap_v1 to nmap_v2
curl -XPOST localhost:9200/_reindex?wait_for_completion=true -H 'Content-Type: application/json' -d '
{"source":{"index":"nmap_v1"},"dest":{"index":"nmap_v2"}}'

## Remove old alias and point to new version
curl -XPOST localhost:9200/_aliases -H 'Content-Type: application/json' -d '
{
    "actions": [
        { "remove": {"alias": "nmap", "index": "nmap_v1"}},
        { "add": {"alias": "nmap", "index": "nmap_v2"}},
        { "remove": {"alias": "nmap_history", "index": "nmap_history_v1"}},
        { "add": {"alias": "nmap_history", "index": "nmap_history_v2"}}
    ]
}'

## Add is_up=true to all fields that didn't already have is_up (legacy data)
curl -X POST "http://localhost:9200/nmap/_doc/_update_by_query?wait_for_completion=true&conflicts=proceed" -H 'Content-Type: application/json' -d'
{   "script": {"inline": "ctx._source.is_up=\"true\"", "lang": "painless"},
    "query": { "bool": { "must_not": {"exists": {"field": "is_up"}}}}
}'


## Creating new index with mapping
curl -XPUT localhost:9200/nmap_v3 -H 'Content-Type: application/json' -d'
{
    "mappings":{"_doc":{"properties":{
        "ctime":{"type":"date"}, 
        "ip":{"type":"ip"}, 
        "scan_id":{"type":"keyword"}, 
        "is_up": {"type": "boolean"}}}}}
'

## Add an explicit mapping for a field to existing indexes
curl -X PUT "localhost:9200/nmap,nmap_history/_mapping/_doc" -H 'Content-Type: application/json' -d'
{
     "properties": {
         "port_count": {
             "type": "integer"
         }
     }
}'
