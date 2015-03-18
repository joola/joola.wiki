---

layout: doc_no_sidebar
title: ElasticSearch
description: Joola + ElasticSearch = Awesome 
permalink: /docs/scale/elasticsearch.html

---

Joola supports [ElasticSearch](https://www.elastic.co/) as a Data Store.

>
Elasticsearch is a search server based on Lucene. It provides a distributed, multitenant-capable full-text search engine with a RESTful web interface and schema-free JSON documents. Elasticsearch is developed in Java and is released as open source under the terms of the Apache License. 

To use ElasticSearch with your Joola cluster:

```bash
$ npm install joola.datastore-elasticsearch
```

In your configuration add the following:

```yaml
store:
  elasticsearch:
    enabled: true
    host: localhost
    log: trace
```

Learn more about [Joola configuration](/docs/intro/configuration.html).