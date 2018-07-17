**Q:** I only want to use the full host name, and only for single-host connection strings. Is there a way to simplify such usage scenario?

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

---

**Q:** The type of server that I'm using supports URL-encoded `user` and `password` parameters, so I don't want those decoded, I want them exactly as they are in the connection string. How can I do this?

**A:** URL encoding/decoding is a symmetric operation, i.e. you can simply re-encode those parameters when needed, using the global `encodeURIComponent` function:

```js
const cs = new ConnectionString(/* your connection string here */);

const encodedUser = cs.user ? encodeURIComponent(cs.user) : '';
const encodedPassword = cs.password ? encodeURIComponent(cs.password) : '';
```
