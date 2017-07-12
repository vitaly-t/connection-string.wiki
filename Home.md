The `connection-string` protocol allows everything to be optional:

### only the protocol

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

```js
parse(':12345');
/* => {
    host: ':12345',
    port: 12345
}*/
```

### user only

```
username@
```
output:
```js
{
    user: 'username'
}
```

### password only

```
:pass123@
```
output:
```js
{
    password: 'pass123'
}
```

### segments only

```
/segment1/segment2
```
output:
```js
{
    segments: ['segment1', 'segment2']
}
```

### parameters only

```
?param1=value1&param2=value2
```
output:
```js
{
    params: {
        param1: value1,
        param2: value2
    }
}
```

## Invalid Examples

* With protocol prefix, but without name:

```
://
```