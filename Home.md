The `connection-string` protocol allows everything to be optional:

### only the protocol

```
abc://
```
output:
```js
{
    protocol: 'abc'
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
    port: 12345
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
    port: 12345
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
    hostname: 'hostname'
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
    port: 12345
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