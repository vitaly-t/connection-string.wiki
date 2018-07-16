**Q:** I only want to use the full host name, and only from single-host connection strings. What is the simplest way to access it?

**A:** You can, for example, extend type `ConnectionString` with a dynamic property, like this:

```js
const ConnectionString = require('connection-string');

Object.defineProperty(ConnectionString.prototype, 'firstHost', {
    get: function () {
        return this.hosts && this.hosts[0].toString();
    }
});
```

Now you can access property `firstHost` for any object of type `ConnectionString` that you create, which will give you the full first host name, or `undefined`, if there were no hosts specified.

