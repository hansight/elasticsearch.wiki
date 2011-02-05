The create index API allows to instantiate an index. ElasticSearch provides support for multiple indices, including executing operations across several indices. Each index created can have specific settings associated with it.

```sh
$ curl -XPUT 'http://localhost:9200/twitter/'

$ curl -XPUT 'http://localhost:9200/twitter/' -d '{
    "settings" : {
        "number_of_shards" : 3,
        "number_of_replicas" : 1
    }
}'
```

Note you do not have to explicitly specify `index` section inside `settings` section._

# Mappings

The create index API allows to provide a set of one or more mappings:

```sh
curl -XPOST localhost:9200/test -d '{
    "settings" : {
        "number_of_shards" : 1
    },
    "mappings" : {
        "type1" : {
            "_source" : { "enabled" : false },
            "properties" : {
                "field1" : { "type" : "string", "index" : "not_analyzed" }
            }
        }
    }
}'
```

#  Index Settings

p. For more information regarding all the different index level settings that can be set when creating an index, please check the "index modules":/docs/elasticsearch/index_modules section.
