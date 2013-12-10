Provides system usage statistics for the management portal

The `stats` object emits stats taken from redis regarding the usage of the joola.io framework.

- [statsEvents](#statsEvents)
- [incr](#incr)



###Functions

####statsEvents()###
Lists all stat events from redis

Configuration elements participating: `config:datasources`.

Events raised via `stats`: `stats:events`

```js
joola.stats.statsEvents();
```


####incr(\[key\], \[callback\])###
Increments a redis stats key
```js
joola.stats.incr('stats:events:upstarts', function(value) {
console.log(value);
});
```


**Parameters**

**[key]**:  *String*,  The key that will be incremented

**[callback]**:  *Function*,  called following execution with errors and results.

---

**License:** *GPL-3.0+ <http://spdx.org/licenses/GPL-3.0+>. Some rights reserved. See LICENSE, AUTHORS*

