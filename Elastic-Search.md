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
DELETE sites/
{
  "query": {
    "match_all": {}
  }
}
```

```
PUT sites-en
{
   "settings":{
      "index":{
         "number_of_shards":6,
         "number_of_replicas":1
      },
      "analysis":{
         "tokenizer":{
            "comma":{
               "type":"pattern",
               "pattern":","
            }
         },
         "filter":{
            "english_stop":{
               "type":"stop",
               "stopwords_path":"stopwords/english.txt"
            },
            "en_US":{
               "type":"hunspell",
               "language":"en_US"
            }
         },
         "analyzer":{
            "en_US":{
               "tokenizer":"standard",
               "filter":[
                  "lowercase",
                  "en_US",
                  "english_stop",
                  "type_as_payload",
                  "asciifolding"
               ]
            },
            "tag_analyzer":{
               "type":"standard",
               "tokenizer":"comma",
               "filter" : [
                  "trim",
                  "asciifolding"
               ]
            }
         }
      }
   },
   "mappings":{
      "properties":{
         "title":{
            "type":"text",
            "analyzer":"en_US",
            "fields":{
               "auto-complete":{
                  "type":"search_as_you_type"
               }
            }
         },
         "link":{
            "type":"keyword"
         },
         "domain":{
            "type":"keyword"
         },
         "page-rank":{
            "type":"double",
            "fields":{
               "rank_feature":{
                  "type":"rank_feature"
               }
            }
         },
         "keywords":{
            "type":"text",
            "analyzer":"en_US"
         },
         "tags":{
            "type":"text",
            "analyzer":"tag_analyzer"
         },
         "text":{
            "type":"text",
            "term_vector":"with_positions_offsets_payloads",
            "store":true,
            "analyzer":"en_US",
            "fields":{
               "raw":{
                  "type":"keyword"
               }
            }
         }
      }
   }
}
```

```
PUT sites-ar
{
   "settings":{
     "index":{
         "number_of_shards":"6",
         "number_of_replicas":"1"
      },
      "analysis":{
          "tokenizer":{
             "comma":{
                "type":"pattern",
                "pattern":","
             }
          },
          "analyzer":{
             "tag_analyzer":{
               "type":"standard",
               "tokenizer":"comma",
               "filter" : [
                  "trim",
                  "asciifolding"
               ]
            }
          }
       }
   },
   "mappings":{
      "properties":{
         "domain":{
            "type":"keyword"
         },
         "keywords":{
            "type":"text",
            "analyzer":"arabic"
         },
         "link":{
            "type":"keyword"
         },
         "page-rank":{
            "type":"double",
            "fields":{
               "rank_feature":{
                  "type":"rank_feature"
               }
            }
         },
         "tags":{
            "type":"text",
            "analyzer":"tag_analyzer"
         },
         "text":{
            "type":"text",
            "fields":{
               "raw":{
                  "type":"keyword"
               }
            },
            "analyzer":"arabic"
         },
         "title":{
            "type":"text",
            "fields":{
               "auto-complete":{
                  "type":"search_as_you_type"
               }
            },
            "analyzer":"arabic"
         }
      }
   }
}
```

Analyzers :
```
persian, english, arabic, russian, spanish
```
lang Detector :
```
fa, en, ar, ru, es
```