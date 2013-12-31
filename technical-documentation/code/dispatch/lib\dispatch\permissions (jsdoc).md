<a name="top" />

[HOME](Home) > [[TECHNICAL DOCUMENTATION]] > [[CODE DOCUMENTATION]] > **lib\dispatch\permissions**

Provides permission management as part of user management.

 joola.io uses the concept of `permissions` to bind permissions together into a groups and then assign to a user. permissions are logical
 entities and provide the developer/user with the ability to manage permissions in a granular fashion while allowing overlap.

- [list](#list)
- [get](#get)
- [add](#add)
- [update](#update)
- [delete](#delete)



####list([callback])###
Lists all defined permissions:

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the list of configured permissions.

Configuration elements participating: `config:authentication:permissions`.

Events raised via `dispatch`: `permissions:list-request`, `permissions:list-done`

```js
joola.dispatch.permissions.list(function(err, result) {
  console.log(err, result);
}
```


---

####get(name, [callback])###
Gets a specific user by username:
- `name` of the permission

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the requested username.

Configuration elements participating: `config:authentication:permissions`.

Events raised via `dispatch`: `permissions:get-request`, `permissions:get-done`

```js
joola.dispatch.permissions.get('test-permission', function(err, result) {
  console.log(err, result);
}
```


---

####add(options, [callback])###
Adds a new data source described in `options`:
- `name` of the new permission
- `permissions` included as part of this permission.

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the newly added permission.

Configuration elements participating: `config:authentication:permissions`.

Events raised via `dispatch`: `permissions:add-request`, `permissions:add-done`

```js
var options = {
  name: 'test-permission',
  permissions: ['access_system']
};

joola.dispatch.permissions.add(options, function(err, result) {
  console.log(err, result);
}
```


---

####update(options, [callback])###
Updates an existing user described in `options`:
- `name` name of the permission (cannot be updated).
- `permissions` permissions to be included as part of the permission

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the updated permission.

Configuration elements participating: `config:authentication:permissions`.

Events raised via `dispatch`: `permissions:update-request`, `permissions:update-done`

```js
var options = {
  name: 'test-permission',
  permissions: ['access_system']
};

joola.dispatch.permissions.update(options, function(err, result) {
  console.log(err, result);
}
```


---

####delete(options, [callback])###
Deletes a permission described in `options`:
- `name` of the permission to delete

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the deleted permission.

Configuration elements participating: `config:authentication:permissions`.

Events raised via `dispatch`: `permissions:delete-request`, `permissions:delete-done`

```js
var options = {
  name: 'test-permission'
};

joola.dispatch.permissions.delete(options, function(err, result) {
  console.log(err, result);
}
```


---

