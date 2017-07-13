## properties format

All output properties allow the following symbols: `a-z`, `A-Z`, `0-9`, `-`, `_`, plus URL-encoded symbols, with the exception of:

* `hostname` doesn't support URL-encoded symbols. It also supports symbol `.` to allow IPv4 addresses, plus a special case for IPv6 addresses that can be in the form of `[2001:0db8::]`.
* `port` allows digits only.

## optional use cases

The `connection-string` protocol is ultimately flexible, and allows everything to be optional.

See the examples below of how various parameters can be passed in, while skipping others.

### protocol only

ends with `://`, though supports 1 or more `/` symbols
```js
parse('abc:/'); //=> {protocol: 'abc'}
parse('abc:///'); //=> {protocol: 'abc'}
```

### protocol + host + port

```js
parse('abc://hostname:12345');
/* => {
    protocol: 'abc',
    host: 'hostname:12345',
    hostname: 'hostname',
    port: 12345
}*/
```

### hostname + port

```js
parse('hostname:12345');
/* => {
    host: 'hostname:12345',
    hostname: 'hostname',
    port: 12345
}*/
```

### host only

```js
parse('hostname');
/* => {
    host: 'hostname',
    hostname: 'hostname'
}*/
```

### port only

starts with `:`, followed by digits
```js
parse(':12345');
/* => {
    host: ':12345',
    port: 12345
}*/
```

### user only

ends with `@`
```js
parse('username@'); //=> {user: 'username'}
```

### password only

starts with `:` and ends with `@`
```js
parse(':pass123@'); //=> {password: 'pass123'}
```

### segments only

starts with `/`
```js
parse('/segment1/segment2'); //=> {segments: ['segment1', 'segment2']}
```

### parameters only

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

### hostname + segments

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