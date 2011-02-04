Filters documents where a specific field has a value in them.

```javascript
{
    "constant_score" : {
        "filter" : {
            "exists" : { "field" : "user" }
        }
    }
}
```

# Caching

The result of the filter is always cached.
