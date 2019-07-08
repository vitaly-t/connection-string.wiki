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

---

**Q:** Can I pass in a complex object as a URL parameter?

**A:** Yes, you can. Before encoding a parameter value, the parser checks if it is a string, and if not - applies `JSON.stringify` to it. To pass in a complex object as a URL parameter, you would need to use `JSON.stringify` first, and then `encodeURIComponent`. And once this library parses and decodes it, apply `JSON.parse` to the value. Alternatively, you can use the library to generate the correct URL for you, like in the example below.

```js
const parse = require('connection-string');

const cs_in = parse('test://', {
    params: {
        // passing in a complex value via defaults:
        value: [123, true, 'hello', {hi: 'there'}]
    }
});

console.log(cs_in.toString());
//=> test://?value=%5B123%2Ctrue%2C%22hello%22%2C%7B%22hi%22%3A%22there%22%7D%5D

// Now the reverse operation:
const cs_out = parse('test://?value=%5B123%2Ctrue%2C%22hello%22%2C%7B%22hi%22%3A%22there%22%7D%5D');

console.log(JSON.parse(cs_out.params.value));
//=> [123, true, 'hello world', {hey: 'there'}]
```

[Virtual Properties]:https://github.com/vitaly-t/connection-string#virtual-properties
