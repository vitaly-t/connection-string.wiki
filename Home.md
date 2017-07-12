The `connection-string` protocol allows everything to be optional.

## Valid Examples

* Using only the protocol:

```
protocol://
```

* Using only the protocol + server

```
protocol://hostname:port
```

* Using the server only

```
hostname:port
```

* Using only segments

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