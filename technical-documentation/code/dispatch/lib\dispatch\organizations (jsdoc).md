<a name="top" />

[HOME](Home) > [[TECHNICAL DOCUMENTATION]] > [[CODE DOCUMENTATION]] > **lib\dispatch\organizations**

Provides organization management as part of user management.

 joola.io uses the concept of `organization` to bind users together into a groups. Organizations are logical business
 entities and provide the developer/user with the ability to manage permissions and filters, based not only on users
 and roles, but also on an organization level.

- [list](#list)
- [get](#get)
- [add](#add)
- [update](#update)
- [delete](#delete)



####list([callback])###
Lists all defined organizations:

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the list of configured organizations.

Configuration elements participating: `config:authentication:organizations`.

Events raised via `dispatch`: `orgs:list-request`, `orgs:list-done`

```js
joola.dispatch.organizations.list(function(err, result) {
  console.log(err, result);
}
```


---

####get(name, [callback])###
Gets a specific user by username:
- `name` of the organization

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the requested username.

Configuration elements participating: `config:authentication:organizations`.

Events raised via `dispatch`: `orgs:get-request`, `orgs:get-done`

```js
joola.dispatch.organizations.get('test-org', function(err, result) {
  console.log(err, result);
}
```


---

####add(options, [callback])###
Adds a new data source described in `options`:
- `name` of the new organization
- `filter` to apply on organization members.

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the newly added organization.

Configuration elements participating: `config:authentication:organizations`.

Events raised via `dispatch`: `orgs:add-request`, `orgs:add-done`

```js
var options = {
  name: 'test-org',
  filter: 'Country=France'
};

joola.dispatch.organizations.add(options, function(err, result) {
  console.log(err, result);
}
```


---

####update(options, [callback])###
Updates an existing user described in `options`:
- `name` name of the organization (cannot be updated).
- `_filter` filter to be applied on organization's members.

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the updated organization.

Configuration elements participating: `config:authentication:organizations`.

Events raised via `dispatch`: `orgs:update-request`, `orgs:update-done`

```js
var options = {
  name: 'test-org',
  _filter: 'Country=France'
};

joola.dispatch.organizations.update(options, function(err, result) {
  console.log(err, result);
}
```


---

####delete(options, [callback])###
Deletes an organization described in `options`:
- `name` of the organization to delete

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains the deleted organization.

Configuration elements participating: `config:authentication:organizations`.

Events raised via `dispatch`: `orgs:delete-request`, `orgs:delete-done`

```js
var options = {
  name: 'test-org'
};

joola.dispatch.organizations.delete(options, function(err, result) {
  console.log(err, result);
}
```


---

