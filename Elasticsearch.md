```
# list alias
curl elasticsearch:9200/_alias

# list indices
curl elasticsearch:9200/_cat/indices?v

# create index
curl -XPUT 'elasticsearch:9200/search_merchants_1?pretty' -d'
{
    "settings" : {
        "index" : {
            "number_of_shards" : 3, 
            "number_of_replicas" : 0 
        }
    }
}'

# create document
curl -XPOST elasticsearch:9200/accounts/person/2 -d'
{
    "name" : "MO",
    "lastname" : "Doe",
    "job_description" : "Systems administrator and Linux specialit"
}'

# delete document
DELETE elasticsearch:9200/accounts/person/1

# delete full index
DELETE elasticsearch:9200/accounts

```

References
https://www.elastic.co/blog/a-practical-introduction-to-elasticsearch