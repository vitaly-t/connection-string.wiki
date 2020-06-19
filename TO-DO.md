Some notes for myself
---------------------

* If somebody decides to use an URL with `~` (tilde) in it, no error will be reported, but it also won't work right. As per [the official document](http://jkorpela.fi/tilde.html), tilde should never be used in URL, rather encoded as `%7E`, which then works with this library fine. Considering how rare the situation would be, not sure it is worth doing anything about.
