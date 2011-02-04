A filter that matches on all documents:

```javascript
{
    "constant_score" : {
        "filter" : {
            "match_all" : { }
        }
    }
}
```
