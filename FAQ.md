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
**A:** Yes, you can. When encoding a parameter value, the parser checks if it is a string, and if not - applies `JSON.stringify` to it, before encoding. In order to pass a complex object, simply do `JSON.stringify` on it, and then `encodeURIComponent`. And once this library parses and decodes it, you will just need to convert it back into object, using `JSON.parse`. See the example below:

```js
const parse = require('connection-string');

const cs = parse('test://', {
    params: {
        // passing in a complex value as default:
        value: [123, true, 'hello world', {hey: 'there'}]
    }
});

console.log(cs.toString());
//=> test://?value=%5B123%2Ctrue%2C%22hello%20world%22%2C%7B%22hey%22%3A%22there%22%7D%5D

// Now the reverse operation:
const cs1 = parse('test://?value=%5B123%2Ctrue%2C%22hello%20world%22%2C%7B%22hey%22%3A%22there%22%7D%5D');

console.log(JSON.parse(cs1.params.value));
//=> [123, true, 'hello world', {hey: 'there'}]
```

[Virtual Properties]:https://github.com/vitaly-t/connection-string#virtual-properties
