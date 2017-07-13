## properties format

Supported URL syntax is compliant with [RFC 3986](https://www.ietf.org/rfc/rfc3986.txt), which includes support for special symbols `-_.+!*'()$%`, as well as URL-encoded symbols.

Special consideration is made for the format of `hostname` and `port`:

* `hostname` only supports regular characters, plus `-.`, to allow hyphens and IPv4 addresses. When `hostname` starts with `[`, it is treated as a special case that represents an IPv6 address, like this: [2001:0db8::]
* `port` allows digits only.

## optional use cases

The `connection-string` protocol is ultimately flexible, and allows everything to be optional.

See the examples below of how various parameters can be passed in, while skipping others.

#### protocol only

ends with `://`, though supports 1 or more `/` symbols
```js
parse('abc:/'); //=> {protocol: 'abc'}
parse('abc:///'); //=> {protocol: 'abc'}
```

#### protocol + hostname + port

```js
parse('abc://server:12345');
/* => {
    protocol: 'abc',
    host: 'server:12345',
    hostname: 'server',
    port: 12345
}*/
```

#### hostname + port

```js
parse('server:12345');
/* => {
    host: 'server:12345',
    hostname: 'server',
    port: 12345
}*/
```

#### hostname only

```js
parse('server');
/* => {
    host: 'server',
    hostname: 'server'
}*/
```

#### port only

starts with `:`, followed by digits
```js
parse(':12345');
/* => {
    host: ':12345',
    port: 12345
}*/
```

#### user only

ends with `@`
```js
parse('username@'); //=> {user: 'username'}
```

#### password only

starts with `:` and ends with `@`
```js
parse(':pass123@'); //=> {password: 'pass123'}
```

#### segments only

starts with `/`
```js
parse('/segment1/segment2'); //=> {segments: ['segment1', 'segment2']}
```

#### parameters only

starts with `?`
```js
parse('?param1=value1&param2=value2');
/* => {
    params: {
        param1: value1,
        param2: value2
    }
}*/
```

#### hostname + segments

it is a special case that requires use of `@` or `:` for distinction from `hostname`.

```js
parse('abc://@/segment1/segment2');
parse('abc://:/segment1/segment2');
/* => {
    protocol: 'abc',
    segments: ['segment1', 'segment2']
}*/
```

## Invalid Examples

* With protocol prefix, but without name:

```
://
```