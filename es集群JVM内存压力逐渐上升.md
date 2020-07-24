## es集群 JVM内存压力逐渐上升 数据节点

### 分析问题
  1. 昂贵的查询
  https://www.elastic.co/guide/en/cloud/current/ec-memory-pressure.html
  2. 宽泛的时间查询
  3. 分片不均匀
  4. field data 或者 index mapping爆炸
  https://aws.amazon.com/de/premiumsupport/knowledge-center/high-jvm-memory-pressure-elasticsearch/?nc1=h_ls

### 解决问题
  1. POST /index_name/_cache/clear?fielddata=true 清除field data  cache缓存 注意清除field data cache会中断正在查询的请求
  2. 扩展heap size到32G
  3. 启动慢查询日志 查看到底那些请求导致jvm上升
  4. 优化search index
  5. 删除旧的或者没在使用的index
  6. 给jvm设置中断器
  7. 清除集群缓存
  https://aws.amazon.com/cn/premiumsupport/knowledge-center/elasticsearch-node-crash/
  
### 回归问题
  查看JVMMemoryPressure的含义
  https://docs.aws.amazon.com/elasticsearch-service/latest/developerguide/aes-handling-errors.html

### 重点问题排查
  - 写入优化
    https://www.easyice.cn/archives/207
  - 读取优化
  - from+size 性能
    https://mp.weixin.qq.com/s?__biz=MzI2NDY1MTA3OQ==&mid=2247483695&idx=2&sn=d662a6b680c8071dd8577854c081a3d7&chksm=eaa82907dddfa01176f7a295ad63289f47b73278b09cbbb5360a220a45ff0108dd9ec7d215d9&scene=21#wechat_redirect
    
  - refresh api主动刷新 禁止刷新 间隔1s刷新 或者延迟更大刷新
    https://juejin.im/post/5b7e2a2c51882543113d80cc
    
  - flush 段从文件系统缓存fsync到磁盘
    https://juejin.im/post/5b7e2a2c51882543113d80cc
  - 这个解决jvm问题的分析
    https://aws.amazon.com/cn/premiumsupport/knowledge-center/elasticsearch-node-crash/
  - 并发控制 解决冲突
    https://juejin.im/post/5c66afb0e51d452a1c6159cc
  - 重新创建索引 rollover index 技术 帮助你用别名控制索引的分列
    https://juejin.im/post/5d3dbb57f265da1b6a34dd2c
  - ebay的es最佳实践
    https://tech.ebayinc.com/engineering/elasticsearch-performance-tuning-practice-at-ebay/
  - 我的es收藏 掘金
    https://juejin.im/collection/5d9b3c9ae51d452439262a9f
