Matches documents that have fields that contain a a term (*not analyzed*). The term query maps to Lucene `TermQuery`. The following matches documents where the user field contains the term `kimchy`:

```javascript
{
    "term" : { "user" : "kimchy" }
}    
```

A `boost` can also be associated with the query:

```javascript
{
    "term" : { "user" : { "value" : "kimchy", "boost" : 2.0 } }
}    
```

Or :

```javascript
{
    "term" : { "user" : { "term" : "kimchy", "boost" : 2.0 } }
}    
```

