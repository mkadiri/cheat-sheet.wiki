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


# create user documents
POST /user-events/user/87
{
  "user_id": 87,
  "transactions": [
    {
      "transaction_id": 3,
      "network_transaction_id": 103,
      "commission": 77
    }
  ]
}

POST /user-events/user/78
{
  "user_id": 78,
  "transactions": [
    {
      "transaction_id": 4,
      "network_transaction_id": 104,
      "commission": 44
    }
  ]
}

# search all documents
GET user-events/_search

# list all indices
GET _cat/indices

# list all documents
GET _search
{
  "query": {
    "match_all": {
    }
  }
} 

```

References
https://www.elastic.co/blog/a-practical-introduction-to-elasticsearch