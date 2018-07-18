This library can easily replace any custom implementation that's in use by so many drivers today.

Ideally, those drivers should adopt this library, providing their own specifics alongside. And while such change may not be readily available, applications that use those still can benefit from using `connection-string` directly.

Here's a list of simplified adapters, for the most popular drivers, converting a connection string into a proprietary connection string/object:

<details>
<summary>Node-Postgres</summary>
<br/>

```js
const cs = new ConnectionString('postgres://...your connection string...');

function get_NodePostgres_connection() {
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

For more details see [node-postgres connection options](https://node-postgres.com/features/connecting).

</details>

<details>
<summary>MySQL</summary>
<br/>

```js
const cs = new ConnectionString('mysql://...your connection string...');

function get_MySQL_connection() {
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

For more details see [MySQL connection options](https://github.com/mysqljs/mysql#connection-options).

</details>

<details>
<summary>MongoDB</summary>
<br/>

MongoDB connection syntax is 100% compatible with this library, and it only supports connection strings.

What makes it still valuable to use this library, is smart default values injection into the connection string, plus you can independently access all the connection parameters whenever you want.

```js
const cs = new ConnectionString('mongodb://...your connection string...');

function get_mongoDB_connection() {
    cs.setDefaults({ user: 'default-user', password: 'default-password', /* etc...*/ });
    return cs.toString();
}
```

</details>

<details>
<summary>MS-SQL</summary>
<br/>

Through a simple adapter we can start using the standard URL connection string for MS-SQL databases, which currently employ only its own proprietary connection string.

```js
const cs = new ConnectionString('mssql://...your connection string...');

function get_MSSQL_connection() {
    const props = {
        'Data Source': cs.hosts ? 'tcp:' + cs.hosts[0].name + ',' + cs.hosts[0].port,
        'Initial Catalog': cs.segments && cs.segments[0],
        'User Id': cs.user,
        'Password': cs.password
    };
    return Object.keys(props).filter(a => props[a]).map(b => b + '=' + props[b]).join(';');
}
```
</details>
