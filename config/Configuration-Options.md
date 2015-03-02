---

layout: doc_no_sidebar
title: Configuration Options
description: Learn how to configure Joola to your needs and scale.
permalink: /docs/config/configuration-options.html

---

Here are all of Joola's configuration options, read further below on how these are used.

| Option | Default | Description |
|------|----|-----|
| version | *none* | **required**, the configuration's version, *semver* style, i.e. `0.0.1`. |
| interfaces.webserver.enabled | `true` | *optional*, is the webserver enabled for this node? Useful if you wish to run process-only nodes. |
| interfaces.webserver.host | `joola` | *optional*, response-header [Server].
| interfaces.webserver.bind | `0.0.0.0` | *optional*, address to bind on.
| interfaces.webserver.port | `8080` | *optional*, port to listen on.
| interfaces.webserver.secureport | `8081` | *optional*, secure port to listen on.
| interfaces.webserver.secure | `false` | *optional*, should SSL be turned on?
| interfaces.webserver.secureonly | `8081` | *optional*, should only SSL be available?
| interfaces.webserver.keyfile | *none*  | *optional*, path to key file.
| interfaces.webserver.certfile | *none*  | *optional*, path to certificate file.
| interfaces.webserver.ca | *none*  | *optional*, path to CA file.
| interfaces.webserver.alloworigin | *none*  | *optional*, *Array* of Allowed Origins.
| interfaces.webserver.headers | *none*  | *optional*, *Array* of HTTP headers for replies.
| interfaces.repl.enabled | `false`  | *optional*, should REPL be available over TCP?
| interfaces.repl.port | `1337`  | *optional*, port to listen on.
| store.stats.punt.port | `3015`  | *optional*, [punt](punt) port to use when reporting stats.
| store.config.redis.dsn | *none*  | *optional*, Redis DSN, i.e. `redis://127.0.0.1`.
| store.config.zookeeper.connectionstring | *none*  | *optional*, Zookeeper connecting string, i.e. `localhost:2181`.
| store.runtime.redis.dsn |*none*  | *optional*, Redis DSN.
| store.dispatch.redis.dsn | *none* | *optional*, Redis DSN.
| store.dispatch.stomp.dsn |*none*  | *optional*, MQ STOMP DSN, i.e. `stomp://guest:guest@127.0.0.1:61613`.
| store.websocket.redis.dsn | *none*  | *optional*, Redis DSN.
| store.logger.console.level | `info` | *optional* stdout debug level.
| store.logger.file.level | `info` | *optional* file output debug level.
| store.logger.file.path | *none* | *optional* path to output log file.
| store.logger.loggly.level | `info` | *optional* loggly output debug level.
| store.logger.loggly.token | *none* | *optional* loggly secure token.
| store.logger.loggly.domain | *none* | *optional* loggly domain.
| store.datastore.[storename].enabled | `true` | *optional* is the data store enabled?
| store.datastore.[storename].[options] | *none* | *optional* options for the data store.
| beacon.wait | `true` | *optional* should Joola wait for MQ ack before replying to *beacon.insert*.
| dispatch.enabled | `false` | *optional* is MQ dispatching enabled?
| authentication.basicauth.enabled | `true` | *optional* is basic authentication enabled?
| authentication.basicauth.enabled_with_http | `false` | *optional* should basic authentication be offered over non SSL?
| authentication.tokens.expireafter | `1200000` | *optional* token expiration period in ms.
| authentication.ratelimits.[role] | `unlimited` | *optional* API request rate limit for this role.
| authentication.force404 | `false` | *optional* reply to 401 errors with a 404 code instead.
