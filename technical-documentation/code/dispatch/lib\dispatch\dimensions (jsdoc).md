<a name="top" />

[HOME](Home) > [[TECHNICAL DOCUMENTATION]] > [[CODE DOCUMENTATION]] > **lib\dispatch\dimensions**

Provides dimension functionality across the framework.

 The `dimensions` dispatch manages the entire flow relating to dimensions, for example: listing or adding a dimension.
 The dispatch follows the guidelines and flow defined in [Disptach Flow](dispatch-flow).

- [list](#list)
- [add](#add)
- [update](#update)
- [delete](#delete)



####list([callback])###
Lists all configured dimensions:

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the list of configured dimension.

Configuration elements participating: `config:dimensions`.

Events raised via `dispatch`: `dimensions:list-request`, `dimensions:list-done`

```js
joola.dispatch.dimensions.list(function(err, result) {
  console.log(err, result);
}
```


---

####get(name, [callback])###
Gets a specific dimension by name:
- `name` of the dimension

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the requested dimension.

Configuration elements participating: `config:dimensions`.

Events raised via `dispatch`: `dimensions:get-request`, `dimensions:get-done`

```js
joola.dispatch.dimensions.get('Test dimension', function(err, result) {
  console.log(err, result);
}
```


---

####add(options, [callback])###
Adds a new dimension described in `options`:
- `name` of the new dimension
- `type` of the new dimension
- `connectionString` for the new dimension

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the newly added dimension.

Configuration elements participating: `config:dimensions`.

Events raised via `dispatch`: `dimensions:add-request`, `dimensions:add-done`

```js
var options = {
  name: 'new dimension',
  type: 'MySQL',
  connectionString: 'tcp://someConnectionString'
};

joola.dispatch.dimensions.add(options, function(err, result) {
  console.log(err, result);
}
```


---

####update(options, [callback])###
Updates a dimension described in `options`:
- `name` of the dimension to update
- the updated `type` of the updated dimension
- the updated `connectionString` for the dimension

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the updated dimension.

Configuration elements participating: `config:dimensions`.

Events raised via `dispatch`: `dimensions:update-request`, `dimensions:update-done`

```js
var options = {
  name: 'existing dimension',
  type: 'MySQL',
  connectionString: 'tcp://someConnectionString'
};

joola.dispatch.dimensions.update(options, function(err, result) {
  console.log(err, result);
}
```


---

####delete(options, [callback])###
Deletes a dimension described in `options`:
- `name` of the dimension to delete

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the deleted dimension.

Configuration elements participating: `config:dimensions`.

Events raised via `dispatch`: `dimensions:delete-request`, `dimensions:delete-done`

```js
var options = {
  name: 'existing dimension',
  type: 'MySQL',
  connectionString: 'tcp://someConnectionString'
};

joola.dispatch.dimensions.delete(options, function(err, result) {
  console.log(err, result);
}
```


---

