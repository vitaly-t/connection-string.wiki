The `connection-string` protocol allows everything to be optional:

* only the protocol:

```
abc://
```
converts into:
```js
{
    protocol: 'abc',
    segments: [],
    params: {}
}
```

* the protocol + server

```
protocol://hostname:port
```

* the server only

```
hostname:port
```

* user only

```
username@
```

* password only

```
:password@
```

* only segments

```
/segment1/segment2
```

* Using only parameters

```
?param1=value1&param2=value2
```

## Invalid Examples

* With protocol prefix, but without name:

```
://
```