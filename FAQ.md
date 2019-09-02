* [Is there a simpler way to access the first host name + port?](#is-there-a-simpler-way-to-access-the-first-host-name--port)
* [How can I specify a Unix-socket host?](#how-can-i-specify-a-unix-socket-host)
* [How to access user name + password as URL-encoded?](#how-to-access-user-name--password-as-url-encoded)
* [Can I pass in a complex type as a URL parameter?](#can-i-pass-in-a-complex-type-as-a-url-parameter)

#### Is there a simpler way to access the first host name + port?

The library supports `hostname` + `port` for that, as documented within [Virtual Properties].

```js
// when supporting multiple hosts:
const host = cs.hosts && cs.hosts[0].name;
const port = cs.hosts && cs.hosts[0].port;

// when supporting only the first host, the above code can be simplified to this:
const host = cs.hostname;
const port = cs.port;
```

---

#### How can I specify a Unix-socket host?

Any host name that either ends with `.sock` or contains `/`, after decoding, is recognized as a Unix socket,
with the host's `type` property set to `socket` after parsing.

Note that in a socket name inside URL, every symbol `/` must be encoded as `%2F`.

```js
// cs - our ConnectionString

// check if the first host is a Unix socket:
const isSocket = cs.hosts && cs.hosts[0].type === HostType.socket;
// which is the same as:
const isSocket = cs.hosts && cs.hosts[0].type === 'socket';
```

---

#### How to access user name + password as URL-encoded?

**Q:** The type of server that I'm using, natively supports URL-encoded `user` and `password`, so I don't want those decoded, I want them exactly as they are in the connection string. How can I do this?

**A:** URL encoding/decoding is a symmetric operation, i.e. you can simply re-encode those parameters when needed, using the global `encodeURIComponent` function:

```js
const cs = new ConnectionString(/* your connection string here */);

const encodedUser = cs.user ? encodeURIComponent(cs.user) : '';
const encodedPassword = cs.password ? encodeURIComponent(cs.password) : '';
```

Alternatively, you can double-encode those, and then no extra work is needed.

---

#### Can I pass in a complex type as a URL parameter?

Yes, you can pass in anything, but after parsing such value will be a string, so you need to apply `JSON.parse` to it, as shown in the example below.

```ts
const {ConnectionString} = require('connection-string');

const s1 = new ConnectionString('test://', {
    params: {
        // passing in a complex value:
        value: [123, true, 'hello', {hi: 'there'}]
    }
});

const connection = s1.toString();
//=> test://?value=%5B123%2Ctrue%2C%22hello%22%2C%7B%22hi%22%3A%22there%22%7D%5D

// the reverse operation:
const s2 = new ConnectionString(connection);

JSON.parse(s2.params.value);
//=> [123, true, 'hello world', {hey: 'there'}]
```

[Virtual Properties]:https://github.com/vitaly-t/connection-string#virtual-properties
