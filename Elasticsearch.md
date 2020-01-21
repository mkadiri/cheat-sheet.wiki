```
### list alias
curl elasticsearch:9200/_alias

# list indices
curl elasticsearch:9200/_cat/indices?v


# create index
curl -XPUT 'elasticsearch:9200/search_merchants_1?pretty' -H 'Content-Type: application/json' -d'{"settings" : {"index" : {"number_of_shards" : 3, "number_of_replicas" : 0 }}}'

```