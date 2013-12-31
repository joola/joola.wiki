<a name="top" />

[HOME](Home) > [[TECHNICAL DOCUMENTATION]] > [[CODE DOCUMENTATION]] > **lib\common\stats**

Provides system usage statistics for the management portal

 The `stats` object emits stats taken from redis regarding the usage of the joola.io framework.

- [statsEvents](#statsEvents)
- [incr](#incr)



####statsEvents()###
Lists all stat events from redis

Configuration elements participating: `config:datasources`.

Events raised via `stats`: `stats:events`

```js
joola.stats.statsEvents();
```


---

####incr([key], [callback])###
Increments a redis stats key

```js
joola.stats.incr(key, function(value) {
 console.log(value);
});
```


---

