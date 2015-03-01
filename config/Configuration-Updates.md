---

layout: doc_no_sidebar
title: Configuration Updates
description: Apply runtime configuration changes to running clusters without downtime.
permalink: /docs/config/configuration-updates.html

---

Config files may contain an optional attribute of `version`. While parsing the configuration file, Joola checks if there already a central configuration store setup, if not it will apply the configuration file into it.
If the store already exists, it will check the store's version against the file, if the file has a higher version it will delete the current central configuration store and apply the file into it.



```yaml
# Config file (YAML), stored in config/default.yml
version: 0.1
stores:
  config:
    redis:
      host: lab01
```
Running Joola for the first time will load the above file into the central configuration store, subsequent runs will not alter the store in any way since the versions match.

If we update the config file and **it's version**, the next run will load the newer version into the central store and propagate it to all connected nodes.

```yaml
# Config file (YAML), stored in config/default.yml
version: 0.2
stores:
  config:
    redis:
      host: lab02
```
Following the update, all nodes will be connecting to `lab02`.

## Runtime configuration

The best way to apply configuration changes is via the SDK.

```js
joola.config.set('config:key', 'value', function(err) {
  if (err)
    throw err; //or something else
});

joola.config.get('config:key', function(err, value) {
  if (err)
    throw err; //or something else
  console.log('config value', value);
});
```

Configuration keys are accessed by replacing the nested `.` with `:`. So, for example, changing the webserver port:

```js
joola.config.set('interfaces:webserver:port', 8585, function(err) {
  if (err)
    throw err; //or something else
});
```