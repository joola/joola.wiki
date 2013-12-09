Provides datasource functionality across the framework

 Uses joola.io [[dispatch-flow]].

 This module is responsible for the entire flow relating to `datasources`, for example: listing or adding a datasource.

- [list](#list)
- [add](#add)
- [update](#update)
- [delete](#delete)



####list()###
Lists all available data sources


---

####add(options, [callback])###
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


---

---

---

**License:** *GPL-3.0+ <http://spdx.org/licenses/GPL-3.0+>. Some rights reserved. See LICENSE, AUTHORS*

