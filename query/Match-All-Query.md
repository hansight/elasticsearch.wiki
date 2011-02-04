A query that matches all documents. Maps to Lucene `MatchAllDocsQuery`.

```javascript
{
    "match_all" : { }
}
```

Which can also have boost associated with it:

```javascript
{
    "match_all" : { "boost" : 1.2 }
}
```
