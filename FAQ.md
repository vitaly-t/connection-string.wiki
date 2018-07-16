**Q:** I only want to use the full host name, and from single-host connection strings. What is the simplest way to do it?

**A:** You can, for example, extend type `ConnectionString` with a property `defaultHost`, like this:

```js
const ConnectionString = require('connection-string');

Object.defineProperty(ConnectionString.prototype, 'defaultHost', {
    get: function () {
        return this.hosts && this.hosts[0].toString();
    }
});
```

Now you can access property `defaultHost` for any object of type `ConnectionString` that you create, which will give you the full host name, or `undefined`, if there were no hosts specified.

