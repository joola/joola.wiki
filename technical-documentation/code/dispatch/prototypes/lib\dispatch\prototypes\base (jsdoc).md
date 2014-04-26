<a name="top" />

[HOME](Home) > [[TECHNICAL DOCUMENTATION]] > [[CODE DOCUMENTATION]] > **lib\dispatch\prototypes\base**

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

