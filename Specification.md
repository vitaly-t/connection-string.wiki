This library was initially inspired by the [MongoDB Connection String](https://github.com/mongodb/specifications/blob/master/source/connection-string/connection-string-spec.rst) implementation. However that implementation allows some deviations from the [Official URI Spec](https://github.com/mongodb/specifications/blob/master/source/connection-string/connection-string-spec.rst), while this library is fully compliant with the spec.

MongoDB deviations from the spec:

* It allows use of `+` in the host name, in the form of `mongodb+srv://`, while the official spec stipulates that every `+` in the URI must be treated the same as `%20`, i.e. space symbol.
