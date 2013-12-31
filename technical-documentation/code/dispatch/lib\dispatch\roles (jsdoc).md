<a name="top" />

[HOME](Home) > [[TECHNICAL DOCUMENTATION]] > [[CODE DOCUMENTATION]] > **lib\dispatch\roles**

Provides role management as part of user management.

 joola.io uses the concept of `roles` to bind permissions together into a groups and then assign to a user. Roles are logical
 entities and provide the developer/user with the ability to manage permissions in a granular fashion while allowing overlap.

- [list](#list)
- [get](#get)
- [add](#add)
- [update](#update)
- [delete](#delete)



####list([callback])###
Lists all defined roles:

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the list of configured roles.

Configuration elements participating: `config:authentication:roles`.

Events raised via `dispatch`: `roles:list-request`, `roles:list-done`

```js
joola.dispatch.roles.list(function(err, result) {
  console.log(err, result);
}
```


---

####get(name, [callback])###
Gets a specific user by username:
- `name` of the role

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the requested username.

Configuration elements participating: `config:authentication:roles`.

Events raised via `dispatch`: `roles:get-request`, `roles:get-done`

```js
joola.dispatch.roles.get('test-role', function(err, result) {
  console.log(err, result);
}
```


---

####add(options, [callback])###
Adds a new data source described in `options`:
- `name` of the new role
- `permissions` included as part of this role.

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the newly added role.

Configuration elements participating: `config:authentication:roles`.

Events raised via `dispatch`: `roles:add-request`, `roles:add-done`

```js
var options = {
  name: 'test-role',
  permissions: ['access_system']
};

joola.dispatch.roles.add(options, function(err, result) {
  console.log(err, result);
}
```


---

####update(options, [callback])###
Updates an existing user described in `options`:
- `name` name of the role (cannot be updated).
- `permissions` permissions to be included as part of the role

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the updated role.

Configuration elements participating: `config:authentication:roles`.

Events raised via `dispatch`: `roles:update-request`, `roles:update-done`

```js
var options = {
  name: 'test-role',
  permissions: ['access_system']
};

joola.dispatch.roles.update(options, function(err, result) {
  console.log(err, result);
}
```


---

####delete(options, [callback])###
Deletes a role described in `options`:
- `name` of the role to delete

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the deleted role.

Configuration elements participating: `config:authentication:roles`.

Events raised via `dispatch`: `roles:delete-request`, `roles:delete-done`

```js
var options = {
  name: 'test-role'
};

joola.dispatch.roles.delete(options, function(err, result) {
  console.log(err, result);
}
```


---

