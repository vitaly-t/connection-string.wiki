This library can easily replace any custom implementation that's in use by many drivers today.

Ideally, those drivers should use this library internally, and provide their own specifics alongside. And while this may not be readily available, applications that use those drivers can still benefit from using `connection-string` directly.

Here's a list of simplified adapters, for the most popular drivers, converting a connection string into a proprietary connection string or object as supported by the driver.

<details>
<summary>PostgreSQL</summary>
<br/>

For [node-postgres] connection:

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

For [mysql] connection:

```js
const cs = new ConnectionString('mysql://...your connection string...');

function get_MySQL_connection() {
    return {
        host: cs.hosts && cs.hosts[0].name,
        port: cs.hosts && cs.hosts[0].port,
        database: cs.segments && cs.segments[0],
        user: cs.user,
        password: cs.password,
        timezone: cs.params && cs.params.timezone

        /* etc, many other URL parameters that are supported */

    };
}
```

For more details see [MySQL connection options](https://github.com/mysqljs/mysql#connection-options).

</details>

<details>
<summary>MongoDB</summary>
<br/>

MongoDB connection syntax is 100% compatible with this library, while supporting strings only.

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

Latest [node-mssql](https://github.com/tediousjs/node-mssql) driver supports connection strings that are 100% compatible with this library, so you can still use it for injecting default values in an easy way, and to be able to access connection parameters from the string independently.

```js
const cs = new ConnectionString('mssql://...your connection string...');

function get_MSSQL_connection() {
    cs.setDefaults({ user: 'default-user', password: 'default-password', /* etc...*/ });
    return cs.toString();
}
```

Alternatively, you can create a connection config object, which is also supported by the driver.

</details>

[node-postgres]:https://github.com/brianc/node-postgres
[mysql]:https://github.com/mysqljs/mysql
