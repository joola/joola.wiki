<a name="top" />

[HOME](Home) > [[TECHNICAL DOCUMENTATION]] > [[CODE DOCUMENTATION]] > **lib\dispatch\collections**

Provides collection management as part of the framework data mapping.

 joola.io uses the concept of `collections` to organize documents into logical sections.
 Collections include definitions on metrics, dimensions and other attributes. that instruct joola.io on how to
 translate the collection's data into insight

 Collections are part of the [Dispatch sub-system]() and can be access from both the server and client side, via
 `joolaio.collections`.

  For more information about collections, please refer to this [section]()
  For additional information about the `dispatch` subsystem, please see this [section]()

- [list](#list)
- [get](#get)
- [add](#add)
- [update](#update)
- [delete](#delete)
- [stats](#stats)
- [maxdate](#maxdate)
- [mindate](#mindate)



####list([callback])###
Lists all defined collections:

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the list of configured collections.

Configuration elements participating: `config:datamap:collections`.

Events raised via `dispatch`: `collections:list-request`, `collections:list-done`

```js
joola.collections.list(function(err, result) {
  console.log(err, result);
}
```


---

####get(id, [callback])###
Gets a specific collection by id:
- `id` of the collection

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the requested collection.

Configuration elements participating: `config:datamap:collections`.

Events raised via `dispatch`: `collections:get-request`, `collections:get-done`

```js
joola.collections.get('dummyCollection', function(err, result) {
  console.log(err, result);
}
```


---

####add(options, [callback])###
Adds a new collection described in `options`:
- `id` of the new collection.
- `name` of the new collection.
- `type` of the new collection (data/lookup).
- `description` of the new collection.
- `dimensions` contained in the new collection.
- `metrics` contained in the new collection.

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the newly added collection object.

Configuration elements participating: `config:datamap:collections`.

Events raised via `dispatch`: `collections:add-request`, `collections:add-done`

```js
var newCollection = {
  id: 'dummyCollection',
  name: 'Dummy Collection',
  description: 'Dummy Collection for docs',
  type: 'data',
  dimensions: {
    timestamp: {
      id: 'timestamp',
      name: 'Date',
      mapto: 'timestamp'
    }
  },
  metrics: {
    visits: {
      id: 'visits',
      Name: 'Visits',
      type: 'int',
      aggregation: 'sum'
    }
  }
};

joola.collections.add(newCollection, function(err, result) {
  console.log(err, result);
}
```


---

####update(options, [callback])###
Updates an existing user described in `options`:
- `id` of the collection to be updated (cannot be changed).
- `name` to update for the existing collection.
- `type` to update for the existing collection.
- `description` to update for the existing collection.
- `dimensions` to update for the existing collection.
- `metrics` to update for the existing collection.

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the updated collection.

Configuration elements participating: `config:datamap:collections`.

Events raised via `dispatch`: `collection:update-request`, `collection:update-done`

```js
var collectionToUpdate = {
  id: 'dummyCollection',
  name: 'Dummy Collection - updated',
  description: 'Dummy Collection for docs - updated',
};

joola.collections.update(collectionToUpdate, function(err, result) {
  console.log(err, result);
}
```


---

####delete(id, [callback])###
Gets a specific collection by id:
- `id` of the collection to delete

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the deleted collection.

Configuration elements participating: `config:authentication:organizations`.

Events raised via `dispatch`: `collections:delete-request`, `collections:delete-done`

```js
joola.collections.delete('dummyCollection', function(err, result) {
  console.log(err, result);
}
```


---

####stats(id, [callback])###
Gets a all known statistics for a collection, including size, number of documents, indexes and more:
- `id` of the collection to get stats for

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the collection's statistics.

Configuration elements participating: `config:datamap:collections`.

Events raised via `dispatch`: `collections:stats-request`, `collections:stats-done`

```js
joola.collections.stats('dummyCollection', function(err, result) {
  console.log(err, result);
}
```


---

####maxdate(id, [key], [callback])###
Gets a specific collection min date by id and optional key:
- `id` of the collection to get min date for
- `key' name of the column to check max date on

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the max date of the collection.

Configuration elements participating: `config:datamap:collections`.

Events raised via `dispatch`: `collections:maxdate-request`, `collections:maxdate-done`

```js
joola.collections.maxdate('dummyCollection', function(err, result) {
  console.log(err, result);
}
```


---

####mindate(id, [key], [callback])###
Gets a specific collection min date by id and optional key:
- `id` of the collection to get min date for
- `key' name of the column to check min date on

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the min date of the collection.

Configuration elements participating: `config:datamap:collections`.

Events raised via `dispatch`: `collections:mindate-request`, `collections:mindate-done`

```js
joola.collections.mindate('dummyCollection', function(err, result) {
  console.log(err, result);
}
```


---

