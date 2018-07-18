This library can easily replace any custom implementation that's in use by so many drivers today.

Ideally, those drivers should adopt this library, providing their own specifics alongside. And while such change may not be readily available, applications that use those still can benefit from using `connection-string` directly.

Here's a list of simple adapters that convert a connection string into a proprietary connection object, for the most popular drivers.

## `node-postgres`

Converting a generic connection string into a connection object supported by [node-postgres].

<details>
<summary><b>Example</b></summary>

```js
const cs = new ConnectionString('postgres://...your connection string...');

function connectionObjectFromString() {
    return {
        host: cs.hosts && cs.hosts[0].name,
        port: cs.hosts && cs.hosts[0].port,
        database: cs.segments && cs.segments[0],
        user: cs.user,
        password: cs.password,
        ssl: (cs.params && 'ssl' in cs.params) ? Boolean(cs.params.ssl) : undefined,
        application_name: cs.params && cs.params.application_name

        /* etc, many other URL parameters that are supported */

    };
}
```
</details>

## `MySQL`

Converting a generic connection string into a connection object supported by [mysql].

<details>
<summary><b>Example</b></summary>

```js
const cs = new ConnectionString('mysql://...your connection string...');

function connectionObjectFromString() {
    return {
        host: cs.hosts && cs.hosts[0].name,
        port: cs.hosts && cs.hosts[0].port,
        database: cs.segments && cs.segments[0],
        user: cs.user,
        password: cs.password,
        timezone: cs.params && cs.params.ssl

        /* etc, many other URL parameters that are supported */

    };
}
```
</details>

[node-postgres]:https://github.com/brianc/node-postgres
[mysql]:https://github.com/mysqljs/mysql
