This  guide is based on the official Elasticsearch installation [guide] (https://www.elastic.co/guide/en/elasticsearch/guide/current/_installing_elasticsearch.html).
## Requirements
The only requirement for installing Elasticsearch is a recent version of Java (Elasticsearch requires at least Java 7). Preferably, the latest version of the official Java from [www.java.com](http://www.java.com).

## Installing Elasticsearch

1. Download the latest version of Elasticsearch from [here](http://www.elasticsearch.org/download/). On linux you can use the following command:  
`curl -L -O http://download.elasticsearch.org/PATH/TO/VERSION.zip`
2. Unzip the downloaded file  
`unzip elasticsearch-$VERSION.zip`
3. Get into the elasticsearch foler
`cd  elasticsearch-$VERSION`
4. Start Elasticsearch 
`bin/elasticsearch`
5. Test elastic search by running
`curl -X GET http://localhost:9200/`.
The response should be similar to:  
  

```
{
  "ok" : true,
  "status" : 200,
  "name" : "Terminatrix",
  "version" : {
    "number" : "0.90.7",
    "build_hash" : "36897d07dadcb70886db7f149e645ed3d44eb5f2",
    "build_timestamp" : "2013-11-13T12:06:54Z",
    "build_snapshot" : false,
    "lucene_version" : "4.5.1"
  },
  "tagline" : "You Know, for Search"
}
```