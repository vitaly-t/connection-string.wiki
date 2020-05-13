Some notes for myself
---------------------

* If somebody decides to use an URL with `~` (tilde) in it, no error will be reported, but it also won't work right. As per [the official document](http://jkorpela.fi/tilde.html), tilde should never be used in URL, rather encoded as `%7E`, which then works with this library fine. Considering how rare the situation would be, not sure it is worth doing anything about.

* To output virtual properties at the end:

```ts
class VirtualProperties {
    hostname?: string;
    port?: number;
    type?: string;

    constructor(cs: ConnectionString) {
        this.hostname = cs.hostname;
        this.port = cs.port;
        this.type = cs.type;
    }
}

(function () {
    // hiding prototype members, to keep the type signature clean:
    ['setDefaults', 'toString', 'hostname', 'port', 'type'].forEach(prop => {
        const desc = <PropertyDescriptor>Object.getOwnPropertyDescriptor(ConnectionString.prototype, prop);
        desc.enumerable = false;
        Object.defineProperty(ConnectionString.prototype, prop, desc);
    });

    let inspecting = false;
    Object.defineProperty(ConnectionString.prototype, inspect.custom, {
        value: function () {
            if (inspecting) {
                return this;
            }
            inspecting = true;
            const res1 = inspect(this, {colors: true});
            const res2 = inspect(new VirtualProperties(this), {colors: true});
            inspecting = false;
            return `${res1}${EOL}${res2}`;
        }
    });
})();
```