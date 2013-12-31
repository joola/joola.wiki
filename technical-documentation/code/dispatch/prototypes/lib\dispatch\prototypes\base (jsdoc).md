<a name="top" />

[HOME](Home) > [[TECHNICAL DOCUMENTATION]] > [[CODE DOCUMENTATION]] > **lib\dispatch\prototypes\base**

the open-source data analytics framework

 Licensed under GNU General Public License 3.0 or later.
 Some rights reserved. See LICENSE, AUTHORS.


####validate([callback])###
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


---

