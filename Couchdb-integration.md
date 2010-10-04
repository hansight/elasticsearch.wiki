# Beware!! Work in Progress....

This tutorial explains the process of setting up ElasticSearch to automatically index data 
in CouchDB and make it search-able. ElasticSearch 0.11 added a feature called Rivers, which
allow it to connect to external systems and keep listening for changes in documents or messages.
On being notified about these changes, Elasticsearch indexes the data and makes it search-able.

Using the Rivers feature, it becomes easy to integrate various systems (content stores) with ElasticSearch.

The Rivers feature supports different plug-ins (for CouchDB, RabbitMQ etc.). By using the CouchDB plugin,
ElasticSearch can be made to index data in CouchDB just be adding a configuration.

# Quick Steps
* [[Setup ElasticSearch|Setting up ElasticSearch]]
* [[Setup CouchDB|http://wiki.apache.org/couchdb/Installation]]
* Create a CouchDB database (named my_couch_db) for indexing (or use an existing one)

```curl -XPUT 'http://couchdb-host:5984/my_couch_db'```

* Configure ElasticSearch to start indexing

```bash
     curl -XPUT 'http://elasticsearc-host:9200/_river/my_es_idx/_meta' -d '{
        "type" : "couchdb",
        "couchdb" : {
            "host" : "couchdb-host",
            "port" : 5984,
            "db" : "my_couch_db",
            "filter" : null
        }
    }'
  ```

# Detailed Setup
## CouchDB
### Features
### Filters
### _changes interface
## CouchDB River
### Configuration
### Data Mapping

# Frequently Asked Questions
