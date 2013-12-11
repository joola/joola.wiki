Provides user management functionality across the framework.

 The `users` dispatch manages the entire flow relating to users, for example: listing or adding a user.
 The module follows the guidelines and flow defined in [Disptach Flow](dispatch-flow).

- [list](#list)
- [add](#add)
- [update](#update)
- [delete](#delete)



####list([callback])###
Lists all defined users:

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the list of configured users.

Configuration elements participating: `config:authentication:users`.

Events raised via `dispatch`: `users:list-request`, `users:list-done`

```js
joola.dispatch.users.list(function(err, result) {
  console.log(err, result);
}
```


---

####add(options, [callback])###
Adds a new data source described in `options`:
- `username` of the new user

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the newly added user.

Configuration elements participating: `config:authentication:users`.

Events raised via `dispatch`: `users:add-request`, `users:add-done`

```js
var options = {
  usernamename: 'newuser'
};

joola.dispatch.users.add(options, function(err, result) {
  console.log(err, result);
}
```


---

####list(options, [callback])###
Deletes a user described in `options`:
- `username` of the user to delete

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the deleted user.

Configuration elements participating: `config:authentication:users`.

Events raised via `dispatch`: `users:delete-request`, `users:delete-done`

```js
var options = {
  username: 'newuser'
};

joola.dispatch.users.delete(options, function(err, result) {
  console.log(err, result);
}
```


---

