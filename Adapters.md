This library can easily replace any custom implementation that's in use by so many drivers today.

Ideally, those drivers should adopt this library, providing their own specifics alongside. And while such change may not be readily available, applications that use those still can benefit from using `connection-string` directly.

Here's a list of simple adapters that convert a connection string into a proprietary connection object, for the most popular drivers.

---

# `node-postgres`

