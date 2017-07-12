|    property    | allowed symbols               | supports URL-encoded symbols |
|:--------------:|:-----------------------------:|:----------------------------:|
| protocol       | `a-z`, `A-Z`, `0-9`, `-`, `_` |              Yes             |
| user           | `a-z`, `A-Z`, `0-9`, `-`, `_` |              Yes             |
| password       | `a-z`, `A-Z`, `0-9`, `-`, `_` |              Yes             |
| hostname       | any, except `:?/[]`           |              No              |
| port           |                 |                            |
| segments       |                 |                            |
| params         |                 |                            |

The `connection-string` protocol allows everything to be optional.

### only the protocol

ends with `://`
```js
parse('abc://'); //=> {protocol: 'abc'}
```

### protocol + server

```js
parse('abc://hostname:12345');
/* => {
    protocol: 'abc',
    host: 'hostname:12345',
    hostname: 'hostname',
    port: 12345
}*/
```

### the server only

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

starts with `:`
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

## Invalid Examples

* With protocol prefix, but without name:

```
://
```