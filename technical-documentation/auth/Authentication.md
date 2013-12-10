joola.io is a secure system, meaning that any request must have a secure context with a valid authentication token.

### Authentication stores


### Security context & tokens


### Logical flow
joola.io uses it's `auth` middleware to check every request and evaluate its validity, here's the logical flow:

[[/images/authentication-flow.png]]

- Incoming request for non-static content
- Check for query string `token` parameter
- If none, check request headers for `joola-token`
- If none, check session for `joola-token`
-> If none, **redirect to login/return 401**
- If exists, validate token not expired
- If token not valid, **return 401**
- If valid, retrieve user details from token
- Check that the user has permission for target action
- If not, **return 500**
- If permissions ok, **process request**

### Custom authentication stores