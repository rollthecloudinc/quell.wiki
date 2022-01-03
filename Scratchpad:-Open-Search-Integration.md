This is the original verti-go elastic search go template for panelpagelistitems.

```json
{ define "panelpages" }}
{
  "query": {
    "bool": {
      "filter": [
        {
            "bool": {
                "must": [
                    {
                        "bool": {
                            "should": [
                                {
                                    "term": {
                                        "entityPermissions.readUserIds.keyword": {
                                            "value": "*"
                                        }
                                    }
                                },
                                {
                                    "term": {
                                        "entityPermissions.readUserIds.keyword": {
                                            "value": "{{ userId .Req }}"
                                        }
                                    }
                                },
                                {
                                    "term": {
                                        "entityPermissions.writeUserIds.keyword": {
                                            "value": "{{ userId .Req }}"
                                        }
                                    }
                                },
                                {
                                    "term": {
                                        "entityPermissions.deleteUserIds.keyword": {
                                            "value": "{{ userId .Req }}"
                                        }
                                    }
                                }
                            ]
                        }
                    }
                    {{ if $.Req.MultiValueQueryStringParameters.path }},
                    {
                        "bool": {
                            "should": [
                                {{ range $index, $value := $.Req.MultiValueQueryStringParameters.path }}{{ if ne $index 0 }},{{ end }}
                                    {
                                        "term": {
                                            "path.keyword": {
                                                "value": "{{ $value }}"
                                            }
                                        }
                                    }
                                {{ end }}
                            ]
                        }
                    }
                    {{ end }}
                ]
            }
        }
      ]
    }
  },
  "size": 1000
}
{{end}}
```

These are the current two variations being used as an open search template. One is to fetch all panel page list items using a wildcard match. The other is to fetch based on matching terms.

```json
POST classified_panelpages/_search/template
{
 "id": "panelpagelistitems",
 "params": {
   "path": {
     "term": {
       "path.keyword": {
         "value": "/formly/marvel/char/select/v1"
       }
     }
   }
 }
}
```

```json
POST classified_panelpages/_search/template
{
 "id": "panelpagelistitems",
 "params": {
   "path": {
     "wildcard": {
       "path.keyword": {
         "value": "*"
       }
     }
   }
 }
}
```

This is the template / script.

```json
POST _scripts/panelpagelistitems
{
  "script": {
    "lang": "mustache",
    "source": "{ \"from\": \"0\", \"size\": \"1000\", \"query\": { \"bool\": { \"filter\": [ { \"bool\": { \"must\": [ { \"bool\": { \"should\": [ {{#toJson}}path{{/toJson}} ] } } ] } } ] } } }"
  }
}
```

There are a few things here I'm not really a fan of. The first is the template has to be strpiped and escaped to be saved. This significantly reduces readability although a tool could be created to do this but that kind of deviates from the purpose of druid. The second is sending JSON in the query string. This is required at the moment because the crud query mechanism doesn't support array values. The path variable being used is broken up into array segments to match against existing panel page list items. Using this method of sending json tightly couples the query to open search. No longer can keyval be used unless a work around or conditional is implemented to change the behavior. That is a bit of a problem considering I would still like the demo to support discovery of panel page list items using idb / keyval.

### Trailing Comma Limitation

Mustache does not provide any elegant means to remove the trailing comma when looping through a list of string and building the should portion of the query by matching using each path as a term.

```json
POST _scripts/panelpagelistitems2
{
  "script": {
    "lang": "mustache",
    "source": "{ \"from\": 0, \"size\": 1000, \"query\": { \"bool\": { \"filter\": [ { \"bool\": { \"must\": [ { \"bool\": { \"should\": [ {{#path}} { \"term\": { \"path.keyword\": { \"value\": \"{{.}}\" } } } {{/path}}, ] } } ] } } ] } } }"
  }
}
```

I think I may be going about this in the wrong way. Instead of making the open search query compatible with the normalized crud query parsing perhaps it would be better to think about it from another perspective. The crud query for open search currently works. What has been broken is the idb query since the param values pass json compatible with open search template. Crud adaptors have queryMappings. The queryMappings are intended to be used to change the default behavior used to map a query param to a json rules engine rule. A new feature to query mapping can be added that would transform path to an engine rule compatible with the keyval adaptor for crud.

I think this will actually be fairly straightforward. Instead of using the value an optional value transformer can be used. The value transformer accepts the value. The transformer can than transform the value anyway it wants.

