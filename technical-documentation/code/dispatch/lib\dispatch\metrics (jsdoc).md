<a name="top" />

[HOME](Home) > [[TECHNICAL DOCUMENTATION]] > [[CODE DOCUMENTATION]] > **lib\dispatch\metrics**

Provides metric functionality across the framework.

 The `metrics` dispatch manages the entire flow relating to metrics, for example: listing or adding a metric.
 The dispatch follows the guidelines and flow defined in [Disptach Flow](dispatch-flow).

- [list](#list)
- [add](#add)
- [update](#update)
- [delete](#delete)



####list([callback])###
Lists all configured metrics:

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the list of configured metric.

Configuration elements participating: `config:metrics`.

Events raised via `dispatch`: `metrics:list-request`, `metrics:list-done`

```js
joola.dispatch.metrics.list(function(err, result) {
  console.log(err, result);
}
```


---

####get(name, [callback])###
Gets a specific metric by name:
- `name` of the metric

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the requested metric.

Configuration elements participating: `config:metrics`.

Events raised via `dispatch`: `metrics:get-request`, `metrics:get-done`

```js
joola.dispatch.metrics.get('Test metric', function(err, result) {
  console.log(err, result);
}
```


---

####add(options, [callback])###
Adds a new metric described in `options`:
- `name` of the new metric
- `type` of the new metric
- `connectionString` for the new metric

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the newly added metric.

Configuration elements participating: `config:metrics`.

Events raised via `dispatch`: `metrics:add-request`, `metrics:add-done`

```js
var options = {
  name: 'new metric',
  type: 'MySQL',
  connectionString: 'tcp://someConnectionString'
};

joola.dispatch.metrics.add(options, function(err, result) {
  console.log(err, result);
}
```


---

####update(options, [callback])###
Updates a metric described in `options`:
- `name` of the metric to update
- the updated `type` of the updated metric
- the updated `connectionString` for the metric

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the updated metric.

Configuration elements participating: `config:metrics`.

Events raised via `dispatch`: `metrics:update-request`, `metrics:update-done`

```js
var options = {
  name: 'existing metric',
  type: 'MySQL',
  connectionString: 'tcp://someConnectionString'
};

joola.dispatch.metrics.update(options, function(err, result) {
  console.log(err, result);
}
```


---

####delete(options, [callback])###
Deletes a metric described in `options`:
- `name` of the metric to delete

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the deleted metric.

Configuration elements participating: `config:metrics`.

Events raised via `dispatch`: `metrics:delete-request`, `metrics:delete-done`

```js
var options = {
  name: 'existing metric',
  type: 'MySQL',
  connectionString: 'tcp://someConnectionString'
};

joola.dispatch.metrics.delete(options, function(err, result) {
  console.log(err, result);
}
```


---

