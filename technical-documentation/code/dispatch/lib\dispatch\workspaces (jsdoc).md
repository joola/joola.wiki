<a name="top" />

[HOME](Home) > [[TECHNICAL DOCUMENTATION]] > [[CODE DOCUMENTATION]] > **lib\dispatch\workspaces**

Provides workspace management as part of user management.

 joola.io uses the concept of `workspace` to bind users together into a groups. workspaces are logical business
 entities and provide the developer/user with the ability to manage permissions and filters, based not only on users
 and roles, but also on an workspace level.

- [list](#list)
- [get](#get)
- [add](#add)
- [update](#update)
- [delete](#delete)



####list([callback])###
Lists all defined workspaces:

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the list of configured workspaces.

Configuration elements participating: `config:workspaces`.

Events raised via `dispatch`: `workspaces:list-request`, `workspaces:list-done`

```js
joola.dispatch.workspaces.list(function(err, result) {
  console.log(err, result);
}
```


---

####get(name, [callback])###
Gets a specific user by username:
- `name` of the workspace

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the requested username.

Configuration elements participating: `config:workspaces`.

Events raised via `dispatch`: `workspaces:get-request`, `workspaces:get-done`

```js
joola.dispatch.workspaces.get('test-workspace', function(err, result) {
  console.log(err, result);
}
```


---

####add(options, [callback])###
Adds a new data source described in `options`:
- `name` of the new workspace
- `filter` to apply on workspace members.

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the newly added workspace.

Configuration elements participating: `config:workspaces`.

Events raised via `dispatch`: `workspaces:add-request`, `workspaces:add-done`

```js
var options = {
  name: 'test-workspace',
  filter: 'Country=France'
};

joola.dispatch.workspaces.add(options, function(err, result) {
  console.log(err, result);
}
```


---

####update(options, [callback])###
Updates an existing user described in `options`:
- `name` name of the workspace (cannot be updated).
- `_filter` filter to be applied on workspace's members.

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the updated workspace.

Configuration elements participating: `config:workspaces`.

Events raised via `dispatch`: `workspaces:update-request`, `workspaces:update-done`

```js
var options = {
  name: 'test-workspace',
  _filter: 'Country=France'
};

joola.dispatch.workspaces.update(options, function(err, result) {
  console.log(err, result);
}
```


---

####delete(options, [callback])###
Deletes an workspace described in `options`:
- `name` of the workspace to delete

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the deleted workspace.

Configuration elements participating: `config:workspaces`.

Events raised via `dispatch`: `workspaces:delete-request`, `workspaces:delete-done`

```js
var options = {
  name: 'test-workspace'
};

joola.dispatch.workspaces.delete(options, function(err, result) {
  console.log(err, result);
}
```


---

