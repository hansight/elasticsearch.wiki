# ES的Package分级

![DSM-001](https://raw.githubusercontent.com/justinxcwan/wiki-images/master/elasticsearch/DSM-001.png)

用IntelliJ的[Dependency Matrix](http://codebetter.com/patricksmacchia/2009/08/24/identify-code-structure-patterns-at-a-glance/)分析ElasticSearch的src/main/java目录可以看到有这几大package：

1    jsr166e 就几个class，支持并发高效修改Long、Double等类型。不需要细究。

2    org.apache.lucene Elasticsearch把修改的Lucene源码部分直接加入自己的源码中。这部分后面有专门wiki谈。
![DSM-002](https://raw.githubusercontent.com/justinxcwan/wiki-images/master/elasticsearch/DSM-002.png)

3    org.elasticsearch Elasticsearch各大package。

4    joda.time.base 对joda时间库的修改，可跳过。

# org.elasticsearch.action

![DSM-003](https://raw.githubusercontent.com/justinxcwan/wiki-images/master/elasticsearch/DSM-003.png)