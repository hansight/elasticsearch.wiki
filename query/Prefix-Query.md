Matches documents that have fields containing terms with a specified prefix. The prefix query maps to Lucene `PrefixQuery`. The following matches documents where the user field contains a term that starts with `ki`:

```javascript
{
    "prefix" : { "user" : "sh" }
}
```

A `boost` can also be associated with the query:

```javascript
{
    "prefix" : { "user" :  { "value" : "ki", "boost" : 2.0 } }
}
```

Or :

```javascript
{
    "prefix" : { "user" :  { "prefix" : "ki", "boost" : 2.0 } }
}
```
