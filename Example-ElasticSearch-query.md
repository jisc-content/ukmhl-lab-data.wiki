The following ElasticSearch query is one generated from the Jisc Historical Texts web search interface. It searches for books published between 1700 and 1800, written by an author called 'Moxon', with the word 'cooking' in either the publication metadata or full text. It retrieves only 'publication' records (not pages) and aggregates them by year of publication:

```
{
  "query": {
    "filtered": {
      "query": {
        "bool": {
          "must": [
            {
              "bool": {
                "should": [
                  {
                    "query_string": {
                      "query": "cooking",
                      "fields": [
                        "_all"
                      ],
                      "default_operator": "AND"
                    }
                  },
                  {
                    "has_child": {
                      "type": "page",
                      "query": {
                        "query_string": {
                          "query": "cooking",
                          "fields": [
                            "text.value"
                          ],
                          "default_operator": "AND",
                          "auto_generate_phrase_queries": true
                        }
                      }
                    }
                  }
                ]
              }
            },
            {
              "query_string": {
                "query": "moxon~",
                "fields": [
                  "author_all_text"
                ],
                "default_operator": "AND",
                "analyzer": "standard"
              }
            }
          ],
          "must_not": [],
          "should": []
        }
      },
      "filter": {
        "and": [
          {
            "type": {
              "value": "publication"
            }
          },
          {
            "or": [
              {
                "and": [
                  {
                    "range": {
                      "lifecycle.publication.date.earliest": {
                        "gte": "1700"
                      }
                    }
                  },
                  {
                    "range": {
                      "lifecycle.publication.date.latest": {
                        "lte": "1800"
                      }
                    }
                  },
                  {
                    "exists": {
                      "field": "lifecycle.publication.date.earliest"
                    }
                  },
                  {
                    "exists": {
                      "field": "lifecycle.publication.date.latest"
                    }
                  }
                ]
              }
            ]
          }
        ]
      }
    }
  },
  "sort": [],
  "aggs": {
    "date": {
      "terms": {
        "field": "lifecycle.publication.date.value",
        "size": 10,
        "shard_size": 10000,
        "order": {
          "_term": "asc"
        },
        "include": "[0-9]{4}"
      }
    }
  }
}
```