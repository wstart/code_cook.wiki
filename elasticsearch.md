## 约定
elasticsearch 有两种模式 
一种是curl
一种是sdk ，sdk以python版本为主
es = Elasticsearch(hosts="xxx") 
curl

## 列出所有的索引

```
curl -XGET 'localhost:9200/_cat/indices?v&pretty'

indexs = es.indices.get_alias()

```

## 模糊查询

```
GET /_search
{
    "query": {
        "query_string" : {
            "default_field" : "content",
            "query" : "this AND that OR thus"
        }
    }
}
```

##  多重聚合
```
#对聚合前的数据要先 map一下
PUT result_content/_mapping/result_content
{
  "properties": {
    "host": { 
      "type":     "text",
      "fielddata": true
    }
  }
}




GET /result_content/_search
{
  "size": 0,
  "aggs": {
    "hosts": {
      "terms": {
        "field": "host"
      },
      "aggs": {
        "signature_id": {
          "terms": {
            "field": "signature_id"
          }
        }
      }
    }
  }
}

```




```
GET /_search    //所有索引，所有type下的所有数据都搜索出来
{
  "query": {
    "match_all": {}
  }
}
GET /test_index/_search    //指定一个index，搜索其下所有type的数据
{
  "query": {
    "match_all": {}
  }
}
GET /test_index,test_index2/_search    //同时搜索两个index下的数据
{
  "query": {
    "match_all": {}
  }
}
GET /*1,*2/_search    //按照通配符去匹配多个索引
{
  "query": {
    "match_all": {}
  }
}
GET /test_index/test_type/_search    //搜索一个index下指定的type的数据
{
  "query": {
    "match_all": {}
  }
}
GET /test_index/test_type,test_type2/_search    //可以搜索一个index下多个type的数据
{
  "query": {
    "match_all": {}
  }
}
GET /test_index,test_index2/test_type,test_type2/_search    //搜索多个index下的多个type的数据
{
  "query": {
    "match_all": {}
  }
}
GET /_all/test_type,test_type2/_search    //可以代表搜索所有index下的指定type的数据
{
  "query": {
    "match_all": {}
  }
}

```