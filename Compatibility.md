This library was initially inspired by the [MongoDB Connection String] implementation, but later extended for a more flexible [optional syntax](https://github.com/vitaly-t/connection-string/wiki#optional-format). However the MongoDB implementation allows some deviations from the [Official URI Spec], while this library is fully compliant with the spec, as it is a generic-purpose library, and not a narrow-use case.

Below are the known compatibility issues with MongoDB spec that contradict the [Official URI Spec]:

### Invalid use of `+` within schema/protocol

MongoDB allows `+` within the schema/protocol, in the form of `mongodb+srv://`, while the official spec stipulates that every `+` in the URI must be treated the same as `%20`, i.e. space symbol. Therefore, if you pass `mongodb+srv://` into this library, you will correctly get `protocol: 'mongodb srv'`, which you would have to fix with `replace(/\s/g, '+')`, specifically for MongoDB.

A better support for a sub-schema would have been `mongodb:srv://` or `mongodb-srv://`, to follow the official URI spec, and produce consistent result of `protocol: 'mongodb:srv'` and `protocol: 'mongodb-srv'` accordingly.

### Invalid use of a simple string

When abbreviated to just a simple string, like `some-name`, MongoDB assumes it to be the database name. This library, however, correctly handles it as the host name: `hosts: [{name: 'some-name', type: 'domain'}]`, plus `hostname: 'some-name'`.

In order to specify just the database name in the short form, it has to be `/some-name`, as the database name is the first element of the path segment within connection string. It will produce `{path: ['some-name']}`.

And if you want just schema + database name, it would be `something:///db-name`, which will produce:

```js
{
    protocol: 'something',
    path: ['db-name']
}
```

It is easy to understand why, if you consider a simple string of `hostname:123`, which is short for host + port.

See more [short-hand syntax examples](https://github.com/vitaly-t/connection-string/wiki#optional-format).

[Official URI Spec]:https://github.com/mongodb/specifications/blob/master/source/connection-string/connection-string-spec.rst
[MongoDB Connection String]:https://github.com/mongodb/specifications/blob/master/source/connection-string/connection-string-spec.rst
