elasticsearch 7.2.0

## Download

Download elasticsearch from [elastic](https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.2.0-linux-x86_64.tar.gz) and extract it.

## Config

change config/elasticsearch.yml to this settings.

`cluster.name: CLUSTER_NAME`

`node.name: node-1`

`network.host: 0.0.0.0`

`discovery.seed_hosts: ["127.0.0.1", "server(1)-ip", "server(2)-ip", ..., "server(n)-ip"]`

`cluster.initial_master_nodes: ["node-1", "node-2", ..., "node-n"]`



## Run

`nohup bin/elasticsearch &`

## Useful links
https://www.elastic.co/guide/en/elasticsearch/reference/7.2/deb.html#deb-repo
https://www.elastic.co/guide/en/elasticsearch/reference/7.x/modules-discovery-bootstrap-cluster.html


## Some Queries
```
PUT /sites
{
  "settings": {
    "index" : {
            "number_of_shards" : 6, 
            "number_of_replicas" : 2 
    },
    "analysis": {
      "filter": {
        "english_stop": {
          "type":       "stop",
          "stopwords":  "_english_" 
        },
        "english_keywords": {
          "type":       "keyword_marker",
          "keywords":   ["example"] 
        },
        "english_stemmer": {
          "type":       "stemmer",
          "language":   "english"
        },
        "english_possessive_stemmer": {
          "type":       "stemmer",
          "language":   "possessive_english"
        }
      },
      "analyzer": {
        "rebuilt_english": {
          "tokenizer":  "standard",
          "filter": [
            "english_possessive_stemmer",
            "lowercase",
            "english_stop",
            "english_keywords",
            "english_stemmer"
          ]
        }
      }
    }
  }
}
```
```
DELETE sites/
{
  "query": {
    "match_all": {}
  }
}
```

```
PUT sites 
{
    "settings": {
        "index": {
            "number_of_shards": 6,
            "number_of_replicas": 2
        },
        "analysis": {
            "normalizer": {
                "tags_normalizer": {
                    "type": "custom",
                    "char_filter": [],
                    "filter": [
                        "lowercase",
                        "asciifolding"
                    ]
                }
            }
        }
    },
    "mappings": {
        "properties": {
            "domain": {
                "type": "keyword"
            },
            "page-rank": {
                "type": "double"
            },
            "keywords": {
                "type": "text",
                "analyzer": "english"
            },
            "tags": {
                "type": "keyword",
                "normalizer": "tags_normalizer"
            },
            "text": {
                "type": "text",
                "fields": {
                    "raw": {
                        "type": "keyword"
                    },
                    "english": {
                        "type": "text",
                        "analyzer": "english"
                    },
                    "persian": {
                        "type": "text",
                        "analyzer": "persian"
                    },
                    "russian": {
                        "type": "text",
                        "analyzer": "russian"
                    },
                    "spanish": {
                        "type": "text",
                        "analyzer": "spanish"
                    },
                    "arabic": {
                        "type": "text",
                        "analyzer": "arabic"
                    }
                }
            }
        }
    }
}
```

```
PUT sites 
{
    "settings": {
        "index": {
            "number_of_shards": 6,
            "number_of_replicas": 2
        },
        "analysis": {
            "normalizer": {
                "tags_normalizer": {
                    "type": "custom",
                    "char_filter": [],
                    "filter": [
                        "lowercase",
                        "asciifolding"
                    ]
                }
            }
        }
    },
    "mappings": {
        "properties": {
            "domain": {
                "type": "keyword"
            },
            "page-rank": {
                "type": "double"
            },
            "keywords": {
                "type": "text",
                "analyzer": "english"
            },
            "tags": {
                "type": "keyword",
                "normalizer": "tags_normalizer"
            },
            "text": {
                "type": "text",
                "fields": {
                    "raw": {
                        "type": "keyword"
                    }
                }
            }
        }
    }
}
```

```
POST sites/_doc/
{
    "domain" : "google.com",
    "page-rank" : "0.12",
    "keywords" : "google gmail images",
    "tags" : "google gmail images searching",
    "text" : "google is a good site that service to us"
}
```
