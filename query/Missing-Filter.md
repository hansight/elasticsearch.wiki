Filters documents where a specific field has no value in them.

```javascript
{
    "constant_score" : {
        "filter" : {
            "missing" : { "field" : "user" }
        }
    }
}
```

# Caching

The result of the filter is always cached.
