**Q:** Is there a simpler way to use just the first host name + port?

**A:** The library supports `hostname` + `port` just for that. See [Virtual Properties].

---

**Q:** The type of server that I'm using, natively supports URL-encoded `user` and `password`, so I don't want those decoded, I want them exactly as they are in the connection string. How can I do this?

**A:** URL encoding/decoding is a symmetric operation, i.e. you can simply re-encode those parameters when needed, using the global `encodeURIComponent` function:

```js
const cs = new ConnectionString(/* your connection string here */);

const encodedUser = cs.user ? encodeURIComponent(cs.user) : '';
const encodedPassword = cs.password ? encodeURIComponent(cs.password) : '';
```

[Virtual Properties]:https://github.com/vitaly-t/connection-string#virtual-properties
