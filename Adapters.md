This library can easily replace any custom implementation that's in use by so many drivers today.

Ideally, those drivers should adopt this library, providing their own specifics alongside. And while such change may not be readily available, applications that use those still can benefit from using `connection-string` directly.

Here's a list of simple adapters that convert a connection string into a proprietary connection object, for the most popular drivers.

---

## `node-postgres`

Example of converting a generic connection string into a valid connection object supported by the [node-postgres] driver.

```js
/* being written */

const cs = new ConnectionString('postgres://...your connection string...');

function convertConnectionString() {
    return {
        host: cs.hosts && cs.hosts[0].name, /* since the driver does not support multiple hosts yet */
        port: cs.hosts && cs.hosts[0].port,
        database: cs.segments && cs.segments[0],
        user: cs.user,
        password: cs.password
    };
}

```

[node-postgres]:https://github.com/brianc/node-postgres
