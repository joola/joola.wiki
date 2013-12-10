Provides datasource functionality across the framework.

The `datasources` dispatch manages the entire flow relating to datasources, for example: listing or adding a datasource.
The dispatch follows the guidelines and flow defined in [Disptach Flow](dispatch-flow).

- [list](#list)
- [add](#add)
- [update](#update)
- [delete](#delete)



###Functions

####list(\[callback\])###
Lists all configured data sources:

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the list of configured datasource.

Configuration elements participating: `config:datasources`.

Events raised via `dispatch`: `datasources:list-request`, `datasources:list-done`

```js
joola.dispatch.datasources.list(function(err, result) {
console.log(err, result);
}
```


**Parameters**

**[callback]**:  *Function*,  called following execution with errors and results.

####add(options, \[callback\])###
Adds a new data source described in `options`:
- `name` of the new data source
- `type` of the new data source
- `connectionString` for the new data source

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the newly added datasource.

Configuration elements participating: `config:datasources`.

Events raised via `dispatch`: `datasources:add-request`, `datasources:add-done`

```js
var options = {
name: 'new datasource',
type: 'MySQL',
connectionString: 'tcp://someConnectionString'
};

joola.dispatch.datasources.add(options, function(err, result) {
console.log(err, result);
}
```


**Parameters**

**options**:  *Object*,  describes the new data source

**[callback]**:  *Function*,  called following execution with errors and results.

####update(options, \[callback\])###
Updates a data source described in `options`:
- `name` of the data source to update
- the updated `type` of the updated data source
- the updated `connectionString` for the data source

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the updated datasource.

Configuration elements participating: `config:datasources`.

Events raised via `dispatch`: `datasources:update-request`, `datasources:update-done`

```js
var options = {
name: 'existing datasource',
type: 'MySQL',
connectionString: 'tcp://someConnectionString'
};

joola.dispatch.datasources.update(options, function(err, result) {
console.log(err, result);
}
```


**Parameters**

**options**:  *Object*,  describes the data source with updated information

**[callback]**:  *Function*,  called following execution with errors and results.

####delete(options, \[callback\])###
Deletes a data source described in `options`:
- `name` of the data source to delete

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the deleted datasource.

Configuration elements participating: `config:datasources`.

Events raised via `dispatch`: `datasources:delete-request`, `datasources:delete-done`

```js
var options = {
name: 'existing datasource',
type: 'MySQL',
connectionString: 'tcp://someConnectionString'
};

joola.dispatch.datasources.delete(options, function(err, result) {
console.log(err, result);
}
```


**Parameters**

**options**:  *Object*,  describes the data source to delete

**[callback]**:  *Function*,  called following execution with errors and results.

---

**License:** *GPL-3.0+ <http://spdx.org/licenses/GPL-3.0+>. Some rights reserved. See LICENSE, AUTHORS*

