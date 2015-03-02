---

layout: doc_no_sidebar
title: Configuration Files
description: Learn about multiple environment support, easy overrides and versioning.
permalink: /docs/config/configuration-files.html

---

Joola reads configuration files stored in the directory specified by the NODE_CONFIG_DIR environment variable, which defaults to the config directory under the process current working directory, `/config`.
Configuration files can be in JavaScript format, JSON format, COFFEE format, or YAML format - whichever you prefer.
Configuration files in the config directory are loaded in the following order:
    default.EXT
    hostname.EXT
    deployment.EXT
    hostname-deployment.EXT
    local.EXT
    local-deployment.EXT

Where EXT can be .yml, .yaml, .coffee, .json, or .js depending on the format you prefer.
hostname is the `$HOST` environment variable if set, otherwise the `$HOSTNAME` environment variable if set, otherwise the hostname found from require('os').hostname().
Once a hostname is found, everything from the first period ('.') onwards is removed. For example, abc.example.com becomes abc
deployment is the deployment type, found in the `$NODE_ENV` environment variable. Defaults to 'development'.

[To learn more about configuration files](http://lorenwest.github.io/node-config/latest/).

## Environment variables
If the `$NODE_CONFIG` environment variable is set, it must be a valid JSON string containing configuration overrides.
These are applied after configuration files have been loaded.

```bash
# This will set the webserver port to 8585
$ export $NODE_CONFIG={"interfaces":{"webserver":{"port":8585}}}
```

Developers can also override specific configuration settings by using the following:

```bash
# This will set the webserver port to 8585
$ export $JOOLA_CONFIG_INTERFACES_WEBSERVER_PORT=8585

# Set MongoDB DSN
$ export JOOLA_STORE_DISPATCH_STOMP_DSN=stomp://guest:guest@127.0.0.1:61613

# Set Stomp DSN
$ export JOOLA_STORE_CACHE_MONGO_DSN=mongodb://localhost:27017/cache
```

## Command line switches
All environment variables described above may also be supplied on the command line.

```bash
$ node Joola.js --NODE_ENV=staging --NODE_CONFIG='{"interfaces":{"webserver":{"port":8585}}}'
```

## Multiple environment configuration
Joola configuration supports overriding default settings with environment speicifc attributes.
Combining these methods allows developers to deploy Joola to different envs/setups while still having complete control over the node's configuration.

```yaml
# Config file (YAML), stored in config/default.yml
stores:
  config:
    redis:
      host: lab01
  dispatch:
    stomp:
      host: lab02
  cache:
    mongodb:
      host: lab03
```

```bash
# Environment variable
# Set Redis host to `lab04`
$ export JOOLA_STORE_CONFIG_REDIS_HOST=lab04

# Then running with 
$ node Joola --store:cache:mongodb:host=lab05

# we have the following configuration applied in runtime
# stores.config.redis.host = lab04
# stores.config.dispatch.stomp.host = lab02
# stores.config.mongodb.host = lab05
```

## SSL certificates

## Public/Production deployment
You will need to obtain a valid SSL certificate and place it somewhere on the filesystem for Joola to find. 
 
In the configuration file, please set the following values:

```yaml
interfaces:webserver:keyfile = <path-to-your-keyfile>
interfaces:webserver:certfile = <path-to-your-certificate>
```

## Local development
The default installation includes SSL certificates to support `localhost` development. These certificates were produced in our labs and you'd probably need to change them to yours to enable easy development.
It's important to note that the default certificates should not and cannot be used in production to protect your servers, their only purpose is to allow easy development by the community.

To generate your own `localhost` certificates, please follow these guidelines:

```bash
$ penssl genrsa -des3 -out server.key 1024
$ openssl req -new -key server.key -out server.csr

# Then, remove the passphrase from the server certificate for avoiding Apache asking you the password everytime you restart it:
$ cp server.key server.key.org
$ openssl rsa -in server.key.org -out server.key

# And then, generate your self-signed certificate
$ openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt
```

Edit your configuration file to point at these files, same as explained in the topic above.

>
Parts of the above documentation have been copied from the [`config`][node-config] module documentation.

[Redis]: http://redis.io
[node-config]: http://lorenwest.github.io/node-config/latest/
