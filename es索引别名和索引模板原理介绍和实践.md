## 索引别名和索引模板解决重建索引的问题

"官方：https://www.elastic.co/guide/en/elasticsearch/reference/7.1/indices-templates.html
           https://www.elastic.co/guide/cn/elasticsearch/guide/current/index-aliases.html"

### 介绍别名
  "索引 别名 就像一个快捷方式或软连接，可以指向一个或多个索引，也可以给任何一个需要索引名的API来使用。"
### 别名功能
  1. 在运行的集群中可以无缝的从一个索引切换到另一个索引 避免线上出问题
  2. 给多个索引分组 (例如， last_three_months) 
  3. 给索引的一个子集创建 视图"
### 不用停机的情况下从旧索引切换带新索引的方式
  有两种方式管理别名： _alias 用于单个操作， _aliases 用于执行多个原子级操作。
  - 首先创建索引 然后别名指向它 我们这里假设新索引是new_index 别名是idx_alias
  - 其次给旧索引(old_index)添加相同别名(idx_alias)
  - 你现在可以查看索引的别名或者那些别名指向这个索引 比如查看idx_alias别名有两个索引new_index和old_index
  - 这个时候你可以通过别名idx_alias搜索任何它下面的所有索引里面的数据
  - 但是这个别名不能用来修改或者插入数据，原因如下
    - 因为索引在指定别名的时候没有指定is_write_index=true，所以用别名创建一条数据或失败 因为默认添加别名的时候is_write_index=false
    - 那我给索引添加上这个属性不就行了吗？可以，你可以为这个别名下的某一个索引添加is_write_index=true 这样你可以用别名更改。
    - 但是问题是加入我想更改别的索引呢？这不是很简单吗 给他在添加别名的时候也设置is_write_index=true这样就行了？确定？最后你拿着别名更新的时候发现 ops，更新失败
    - es提示你：别名不能指定多个写索引，必须是一个。
    - 代码如下：
      ```
      第一种情况 只给某一个索引添加别名 并且是可写的
      索引添加别名
      POST /_aliases
      {
          "actions" : [
              { "add" : { "index" : "video_tags_20200723", "alias" : "video_tags_alias", "is_write_index": true} }
          ]
      }
      
      # 修改vid
      PUT /video_tags_alias/_doc/15955102128546220159
      {
        "vid" : "15955102128546220159",
        "uid" : "988680681083248640",
        "status" : 0,
        "index": "15955102128546220159",
        "created_at" : 1595574953075,
        "updated_at" : 1595574953075
      }
      
      修改成功 我们给这个别名添加第二个索引 并且是可写的
      # 第二种情况 只给两个索引添加别名 并且是可写的
      # 给索引添加别名 这样两个索引video_tags_20200723 和 video_tags_20200724 都有相同的别名video_tags_alias 并且是可写的
      POST /_aliases
      {
          "actions" : [
              { "add" : { "index" : "video_tags_20200724", "alias" : "video_tags_alias", "is_write_index": true} }
          ]
      }
      
      添加成功了 说明es可以让你把两个索引都设置为可写的 
      
      # 修改vid
      PUT /video_tags_alias/_doc/15955102128546220159
      {
        "vid" : "15955102128546220159",
        "uid" : "988680681083248640",
        "status" : 0,
        "index": "15955102128546220159",
        "created_at" : 1595574953075,
        "updated_at" : 1595574953075
      }
      但是当我修改上面vid的时候 报错了
      {
        "error": {
          "root_cause": [
            {
              "type": "illegal_state_exception",
              "reason": "alias [video_tags_alias] has more than one write index [video_tags_20200723,video_tags_20200724]"
            }
          ],
          "type": "illegal_state_exception",
          "reason": "alias [video_tags_alias] has more than one write index [video_tags_20200723,video_tags_20200724]"
        },
        "status": 500
      }
      哦 懂了没？哈哈哈哈  所以不要试图用别名更新索引数据哦 
      ```
      
### 基于时间的索引 http://russellluo.com/2017/05/elasticsearch-time-based-indices.html
### 对于基于时间的索引的补充 https://www.jianshu.com/p/f67b046b4d3f
### 补充 https://cloud.tencent.com/developer/article/1548322  https://segmentfault.com/a/1190000019910611
### 实践
  - 建立索引模板 【指定别名和匹配正则模式以及settings和mappings】
    ```
    PUT /_template/video_tags_template
    {
      "template": "video_tags_*",
      "aliases": {
        "video_tags_alias": {}
      },
      "settings": {
        "number_of_shards": 1
      },
      "mappings" : {
          "properties" : {
            "OpUidTids" : {
              "type" : "integer"
            },
            "OpVidTids" : {
              "type" : "integer"
            },
            "created_at" : {
              "type" : "date",
              "format" : "yyyy-MM-dd HH:mm:ss||yyyy-MM-dd||epoch_millis||strict_date_optional_time"
            },
            "index" : {
              "type" : "text",
              "fields" : {
                "keyword" : {
                  "type" : "keyword",
                  "ignore_above" : 256
                }
              }
            },
            "op_utids" : {
              "type" : "long"
            },
            "op_vtids" : {
              "type" : "long"
            },
            "status" : {
              "type" : "integer"
            },
            "tids" : {
              "type" : "integer"
            },
            "uid" : {
              "type" : "keyword"
            },
            "updated_at" : {
              "type" : "date",
              "format" : "yyyy-MM-dd HH:mm:ss||yyyy-MM-dd||epoch_millis||strict_date_optional_time"
            },
            "vid" : {
              "type" : "keyword"
            }
          }
        }
    }
    ```
  - 给当前或者原有的索引建立相同别名【因为模板只能对新增加的索引有效】
    ```
    给索引添加别名
    POST /_aliases
    {
        "actions" : [
            { "add" : { "index" : "video_tags", "alias" : "video_tags_alias" } }
        ]
    }
    ```
  - 查看模板 
    GET /_template/video_tags_template
  - 删除模板
    DELETE /_template/video_tags_template
  - 建立完索引之后 我们就可以通过代码实现自动创建索引了 代码如下
    ```
    1. 定义索引前缀
    const VideoTagsIndex = "video_tags"
    
    2.put一条数据
    func TestPutForOp(t *testing.T)  {
       vt := &es_tags.VideoTags{}
       vt.Uid = "test3"
       vt.Vid = "test3"
       vt.Tids = []int{2, 3, 4, 5, 1}
       vt.OpUidTids = []int{1,2,3,4}
       vt.OpVidTids = []int{1,2,3,4}
    
       //这是索引生成的地方
       vt.Index = fmt.Sprintf("%s_%s", es_tags.VideoTagsIndex, utils.GetCurrentMonth())
       vt.CreatedAt = utils.GetNowTimestampMillsecond()
       vt.UpdatedAt = utils.GetNowTimestampMillsecond()
       esClient, err := GetEsClient("default")
       vt.JsonPrint()
       if err == nil {
          jstring, err := vt.DumpJson()
          if err != nil {
             t.Fatalf(err.Error())
          }
          fmt.Printf("Insert json String: %s\n", jstring)
          indexRes, er := Put(esClient, vt.Index, vt.Vid, vt)
          if er == nil {
             fmt.Printf("putted Resuilt :%#v\n", indexRes)
          }
       }
    } 

    3.用别名查看
    
    GET video_tags_alias/_search
    {
      "query": {
        "match": {
          "vid": "test3"
        }
      }
    }
    ```
    
    
  - 查看成功 写入成功 代表索引模板和索引创建成功 并且别名也是成功的
  - 我们这里在查下之前在用的索引
    ```
    GET video_tags_alias/_search
    {
      "query": {
        "match": {
          "vid": "15942838706377694086"
        }
      }
    }
    ```
  - 发现之前的索引在建立别名之后 用别名查询也是对的 所以大功告成
  - ⚠️但是有个问题就是别名在oliver elastic中的Get不能使用 最后改成了search查询
  - put走索引模板 查询走别名 模板创建的时候会自动创建别名 所以别名搜索无需担心只搜索一个索引的问题 别名可以匹配模板内所有别名
  - 总结：代码中读的地方用别名替换 在写的地方用当前日期动态生成索引替换 这样在删除旧的索引或者新建索引的时候一切都不用care  这就是索引模板的好处 别名的好处
### TODO：明天替换旧的索引 改成新的；增加一个处理现在月份索引的脚本；两个脚本同时存在，当旧的索引都更新over了，那么直接删除这部分脚本，保留最新的脚本
