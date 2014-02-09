<a name="top" />

[HOME](Home) > [[TECHNICAL DOCUMENTATION]] > [[CODE DOCUMENTATION]] > **lib\dispatch\users**

Provides user management functionality across the framework.

 The `users` dispatch manages the entire flow relating to users, for example: listing or adding a user.
 The module follows the guidelines and flow defined in [Disptach Flow](dispatch-flow).

- [list](#list)
- [get](#get)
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

####get(username, [callback])###
Gets a specific user by username:
- `username` of the user

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the requested user.

Configuration elements participating: `config:authentication:users`.

Events raised via `dispatch`: `users:get-request`, `users:get-done`

```js
joola.dispatch.users.get('tester', function(err, result) {
  console.log(err, result);
}
```


---

####getByToken(token, [callback])###
Gets a specific user by username:
- `token` to translate into user.

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the requested user.

Configuration elements participating: `config:authentication:users`.

Events raised via `dispatch`: `users:getByToken-request`, `users:getByToken-done`

```js
joola.dispatch.users.getByToken('12345', function(err, result) {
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
  username: 'newuser'
};

joola.dispatch.users.add(options, function(err, result) {
  console.log(err, result);
}
```


---

####update(options, [callback])###
Updates an existing user described in `options`:
- `username` name of the user (cannot be updated)
- `displayName` pretty name for the user.

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the updated user.

Configuration elements participating: `config:authentication:users`.

Events raised via `dispatch`: `users:update-request`, `users:update-done`

```js
var options = {
  username: 'newuser',
  displayName: 'updated display name'
};

joola.dispatch.users.update(options, function(err, result) {
  console.log(err, result);
}
```


---

####delete(options, [callback])###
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

####verifyAPIToken(username, password)###
Authenticates a user given username/password
- `username` contains username to authenticate
- `password` contains plain password for comparison to stored hash

The function returns on completion a boolean indicating if the user is authenticated

Events raised via `dispatch`: `users:authenticate-request`, `users:authenticate-done`

```js
var plainPassword = 'password'
var authenticated = joola.dispatch.users.authenticate('user', 'password');
console.log(authenticated);
```


**Returns**

*string*,  hashed password with the hash.

---

