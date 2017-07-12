The `connection-string` protocol allows everything to be optional:

### only the protocol

```
abc://
```
output:
```js
{
    protocol: 'abc',
    segments: [],
    params: {}
}
```

### the protocol + server

```
abc://hostname:12345
```
output:
```js
{
    protocol: 'abc',
    host: 'hostname:12345',
    hostname: 'hostname',
    port: 12345,
    segments: [],
    params: {}
}
```

### the server only

```
hostname:12345
```
output:
```js
{
    host: 'hostname:12345',
    hostname: 'hostname',
    port: 12345,
    segments: [],
    params: {}
}
```

### host only

```
hostname
```
output:
```js
{
    host: 'hostname',
    hostname: 'hostname',
    segments: [],
    params: {}
}
```

### port only

```
:12345
```
output:
```js
{
    host: ':12345',
    port: 12345,
    segments: [],
    params: {}
}
```

### user only

```
username@
```
output:
```js
{
    user: 'username'
    segments: [],
    params: {}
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
    segments: [],
    params: {}
}
```

### segments only

```
/segment1/segment2
```
output:
```js
{
    segments: ['segment1', 'segment2'],
    params: {}
}
```

### parameters only

```
?param1=value1&param2=value2
```
output:
```js
{
    segments: [],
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