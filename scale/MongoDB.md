---

layout: doc_no_sidebar
title: MongoDB
description: MongoDB is a widely used, reliable data store 
permalink: /docs/scale/mongodb.html

---

Joola supports [MongoDB](http://mongodb.org/) as a Data Store.

>
MongoDB is an open source, document-oriented database designed with both scalability and developer agility in mind. Instead of storing your data in tables and rows as you would with a relational database, in MongoDB you store JSON-like documents with dynamic schemas. 

To use MongoDB with your Joola cluster:

```bash
$ npm install joola.datastore-mongodb
```

In your configuration add the following:

```yaml
store:
  mongodb:
    enabled: true
    host: localhost
```

Learn more about [Joola configuration](/docs/intro/configuration.html).