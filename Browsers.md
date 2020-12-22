The easiest way to use this library from a browser is via TypeScript, so you can bundle it any way you want. And that's why this library doesn't ship with the browser file, to avoid bloating.

If, however, you do need to include it manually into an HTML page, you can create such browser-compatible file yourself, using [Browserify], as shown below.

Here we generate a single `connection-string.js` file, with complete library, which then can be included directly into any HTML page, with everything available from `cs` namespace (which you can change).

1. Create folder `generate` somewhere, and make it current.
2. Install [Browserify], by running `npm i browserify`
3. Install `connection-string`, by running `npm i connection-string`
4. Generate file `connection-string.js` with this command:

```shell
node ./node_modules/browserify/bin/cmd.js ./node_modules/connection-string/dist/index.js -o connection-string.js -s cs
```

5. Copy generated `connection-string.js` file into your project.

Now any HTML file that includes `connection-string.js` will be able to access everything via `cs` namespace:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <script src="./connection-string.js"></script>
</head>
<body>
    <script>
        console.log(new cs.ConnectionString('test://localhost:123'));
        // You also have access to cs.HostType
    </script>
</body>
</html>
```

P.S. You might also want to [uglify] production version of the `connection-string.js` file.

[Browserify]:http://browserify.org/
[uglify]:https://github.com/mishoo/UglifyJS
