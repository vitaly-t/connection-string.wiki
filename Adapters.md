This library can easily replace any custom implementation that's in use by so many drivers today.

Ideally, those drivers should adopt this library, providing their own specifics alongside. And while such change may not be readily available, applications that use those still can benefit from using `connection-string` directly.

Here's a list of simple adapters that convert a connection string into a proprietary connection object, for the most popular drivers.

---

## `node-postgres`

Example of converting a generic connection string into a valid connection object supported by [node-postgres].

```js
const cs = new ConnectionString('postgres://...your connection string...');

function connectionConfigFromString() {
    return {
        host: cs.hosts && cs.hosts[0].name,
        port: cs.hosts && cs.hosts[0].port,
        database: cs.segments && cs.segments[0],
        user: cs.user,
        password: cs.password,
        ssl: (cs.params && 'ssl' in cs.params) ? Boolean(cs.params.ssl) : undefined,
        poolSize: cs.params && 'poolSize' in cs.params ? Number(cs.params.poolSize) : undefined
        application_name: cs.params && cs.params.application_name

        /* etc, there are many more parameters supported */

    };
}

```

[node-postgres]:https://github.com/brianc/node-postgres
