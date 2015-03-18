---

layout: doc_no_sidebar
title: Zookeeper
description: Use Zookeeper for configuration and discovery.
permalink: /docs/scale/zookeeper.html

---


Joola can use [Apache Zookeeper](http://zookeeper.apache.org/) for its configuration and discovery services.

```yaml
store:
  config:
    zookeeper:
      connectionstring: localhost:2181
```

Learn more about [Joola configuration](/docs/intro/configuration.html).