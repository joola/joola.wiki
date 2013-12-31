<a name="top" />

[HOME](Home) > [[TECHNICAL DOCUMENTATION]] > [[CODE DOCUMENTATION]] > **lib\dispatch\datatables**

Provides datatable functionality across the framework.

 The `datatables` dispatch manages the entire flow relating to datatables, for example: listing or adding a datatable.
 The dispatch follows the guidelines and flow defined in [Disptach Flow](dispatch-flow).

- [list](#list)
- [add](#add)
- [update](#update)
- [delete](#delete)



####list([callback])###
Lists all configured data tables:

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the list of configured datatable.

Configuration elements participating: `config:datatables`.

Events raised via `dispatch`: `datatables:list-request`, `datatables:list-done`

```js
joola.dispatch.datatables.list(function(err, result) {
  console.log(err, result);
}
```


---

####get(name, [callback])###
Gets a specific data table by name:
- `name` of the data table

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the requested datatable.

Configuration elements participating: `config:datatables`.

Events raised via `dispatch`: `datatables:get-request`, `datatables:get-done`

```js
joola.dispatch.datatables.get('Test data table', function(err, result) {
  console.log(err, result);
}
```


---

####add(options, [callback])###
Adds a new data table described in `options`:
- `name` of the new data table
- `type` of the new data table
- `connectionString` for the new data table

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the newly added datatable.

Configuration elements participating: `config:datatables`.

Events raised via `dispatch`: `datatables:add-request`, `datatables:add-done`

```js
var options = {
  name: 'new datatable',
  type: 'MySQL',
  connectionString: 'tcp://someConnectionString'
};

joola.dispatch.datatables.add(options, function(err, result) {
  console.log(err, result);
}
```


---

####update(options, [callback])###
Updates a data table described in `options`:
- `name` of the data table to update
- the updated `type` of the updated data table
- the updated `connectionString` for the data table

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the updated datatable.

Configuration elements participating: `config:datatables`.

Events raised via `dispatch`: `datatables:update-request`, `datatables:update-done`

```js
var options = {
  name: 'existing datatable',
  type: 'MySQL',
  connectionString: 'tcp://someConnectionString'
};

joola.dispatch.datatables.update(options, function(err, result) {
  console.log(err, result);
}
```


---

####delete(options, [callback])###
Deletes a data table described in `options`:
- `name` of the data table to delete

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the deleted datatable.

Configuration elements participating: `config:datatables`.

Events raised via `dispatch`: `datatables:delete-request`, `datatables:delete-done`

```js
var options = {
  name: 'existing datatable',
  type: 'MySQL',
  connectionString: 'tcp://someConnectionString'
};

joola.dispatch.datatables.delete(options, function(err, result) {
  console.log(err, result);
}
```


---

