## properties format

The URL syntax is compliant with [RFC 3986](https://www.ietf.org/rfc/rfc3986.txt), including support for special symbols `-_.+!*'()$`, as well as [URL-encoded symbols]. This module extends such syntax for the `protocol` also.

Special considerations are for the format of `hostname` and `port`:

* `hostname` only supports letters, plus `0-9.-` for hyphened names and IPv4 addresses. When `hostname` starts with `[`, it is a special case of an IPv6 address. Example: `[2001:0db8::]`.
* `port` allows digits only, and it can be 0 or greater.

## optional format

The `connection-string` protocol is ultimately flexible, and allows __everything__ to be optional.

See from examples below how various parameters can be passed in, while skipping others.

#### protocol only

ends with `://`
```js
parse('abc://'); //=> {protocol: 'abc'}
parse('my%20protocol://'); //=> {protocol: 'my protocol'}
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

#### protocol + segments

```js
parse('abc:///segment1/segment2');
/* => {
    protocol: 'abc',
    segments: ['segment1', 'segment2']
}*/
```

#### protocol + parameters

```js
parse('abc://?param1=one&param2=two');
/* => {
    protocol: 'abc',
    params: {
        param1: 'one',
        param2: 'two'
    }
}*/
```

The list of examples above shows only the most interesting cases, but you can combine them as you want, and the parser will recognize all the right parameters.

[URL-encoded symbols]:https://www.w3schools.com/tags/ref_urlencode.asp

