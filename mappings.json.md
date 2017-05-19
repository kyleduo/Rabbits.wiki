**mappings.json** lays in assets path. It mainly contains the mappings used for url matching.

Here is the example from Demo project:

```json
{
  "version": 1,
  "allowed_hosts": [
    "allowed.kyleduo.com"
  ],
  "mappings": {
    "demo://rabbits.kyleduo.com": "MAIN",
    "demo://rabbits.kyleduo.com/test": "TEST",
    "demo://rabbits.kyleduo.com/test/listing": "LISTING",
    "demo://rabbits.kyleduo.com/test/{testing}": "TEST",
    "demo://rabbits.kyleduo.com/test_fragment": "TEST_F",
    "demo://rabbits.kyleduo.com/second/{id:l}": "SECOND",
    "demo://rabbits.kyleduo.com/common": "COMMON",
    "demo://rabbits.kyleduo.com/dump": "DUMP",
    "demo://rabbits.kyleduo.com/web": "WEB",
    "demo://rabbits.kyleduo.com/crazy/{name:s}/{age:i}/{finish:b}/end": "CRAZY"
  }
}
```

`mappings` object is the main part. It is a map from url to page name. Rabbits use these rules to find which page to open.
`allowed_hosts` used when you have multiple hosts to match. all mapping rules in mappings part will also match url with hosts in `allowed_hosts` part.

### URL pattern
There are some rules when write a url in mappings.json.
1. Url must match this pattern `[scheme]://[domain]/[path]/[path]`.
2. Url must not end up with “/”.
3. Url must not contains query and fragment parts.

Rabbits also support REST params in mappings.json. To declare a restful param in url, wrap the param name using braces, like this `{id}`. Rabbits support **6** param types: int as **i**, long as **l**, float as **f**, double as **d**, string as **s**, boolean as **b**. You can declare the type of param in format of this:

```
{param:type}
```

By default, params were treated as string. Here is an example:

```
"demo://library.kyleduo.com/books/{id:l}" : "BOOK_ACT"
```

When route using url `demo://library.kyleduo.com/books/1234`, Rabbits will open the page named **BOOK_ACT** and pass `id=1234` as an intent extra param.