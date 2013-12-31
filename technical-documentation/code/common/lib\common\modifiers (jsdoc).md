<a name="top" />

[HOME](Home) > [[TECHNICAL DOCUMENTATION]] > [[CODE DOCUMENTATION]] > **lib\common\modifiers**

Includes different prototype modifiers used by joola.io

 joola.io requires some additional support for prototype modification, for example, extending Date to support format.



####Date.prototype.format(formatString)###
Modifies Date to support formatting

The function returns on completion a formatted string based on `formatString` from the Date object:

```js
var formatted = new Date().format('yyyy-mm-dd hh:mm:ss.fff');
```


**Returns**

*string*,  the formatted string from the date.

---

####Object.defineProperty.toJSON()###
Modifies the built-in `toJSON` property of the `Error` object.

The function extends the `Error` prototype and changes the `toJSON` function
to support JSON.stringify of Error object.

```js
new Error('Test error').toJSON();
```


---

