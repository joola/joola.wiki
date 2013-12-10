 joola.io


 Licensed under GNU General Public License 3.0 or later.
 Some rights reserved. See LICENSE, AUTHORS.



####validateAction()###
Validates the request has required parameters and that the user has permission to access the `action`.
The `action` parameter holds an endpoint, for example `joola.dispatch.datasources.list`. The endpoint includes a list
of allowed parameters and the actual list sent `req.params` is inspected. If a parameter exists in `req.params`, but not
in the allow list, it is ignored and not passed along to the `action`.
The next step is to validate permissions, for that the user is retrieved from `req.user` which was set earlier by `validateToken`.
The endpoint holds a list of allowed `roles` and the existing user roles is compared against it.
If all conditions are met, then the function calls a callback with a `true` result.

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains a {boolean} indicating if the action is validated.

Configuration elements participating: `config:authentication`.

```js
var action = joola.dispatch.datasources.list;
//req is an http request with a valid token
joola.auth.validateAction(action, req, res, function(err, bValidToken) {
	console.log(err, bValidToken);
}
```


---

####validateAction(action, req, res, callback)###
Validates the request has required parameters and that the user has permission to access the `action`.
The `action` parameter holds an endpoint, for example `joola.dispatch.datasources.list`. The endpoint includes a list
of allowed parameters and the actual list sent `req.params` is inspected. If a parameter exists in `req.params`, but not
in the allow list, it is ignored and not passed along to the `action`.
The next step is to validate permissions, for that the user is retrieved from `req.user` which was set earlier by `validateToken`.
The endpoint holds a list of allowed `roles` and the existing user roles is compared against it.
If all conditions are met, then the function calls a callback with a `true` result.

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.
- `result` contains a {boolean} indicating if the action is validated.

Configuration elements participating: `config:authentication`.

```js
var action = joola.dispatch.datasources.list;
//req is an http request with a valid token
joola.auth.validateAction(action, req, res, function(err, bValidToken) {
	console.log(err, bValidToken);
}
```


---

####middleware()###
The actual middleware function that handles every incoming request for non-static resources and actions.
The main logic flow is:
 - Check if action/resource is whitelisted
 - Try to locate a token for this request, if none show login/401
 - Validate the token
 - Validate the route
 - If all is well, run the request

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.

Configuration elements participating: `config:authentication`.

Events raised via `dispatch`: `auth:login-request`, `auth:login-success`, `auth:login-fail`


---

####middleware(req, res, next)###
The actual middleware function that handles every incoming request for non-static resources and actions.
The main logic flow is:
 - Check if action/resource is whitelisted
 - Try to locate a token for this request, if none show login/401
 - Validate the token
 - Validate the route
 - If all is well, run the request

The function calls on completion an optional `callback` with:
- `err` if occured, an error object, else null.

Configuration elements participating: `config:authentication`.

Events raised via `dispatch`: `auth:login-request`, `auth:login-success`, `auth:login-fail`


---

