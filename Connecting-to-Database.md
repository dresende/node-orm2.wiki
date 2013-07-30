Before connecting, you will need a supported driver. Here's the drivers and versions that are tested, add the ones you need to your `package.json`.

 driver                | npm package                | version
:----------------------|:---------------------------|:-----
 mysql                 | mysql                      | 2.0.0-alpha8
 postgres<br/>redshift | pg                         | ~1.0.0
 sqlite                | sqlite3                    | 2.1.7
 mongodb               | mongodb                    | 1.3.11

These are the versions tested. Use others (older or newer) at your own risk.

For example, to use `mysql` just do:

```sh
npm install mysql@2.0.0-alpha8 --save
```

To connect to a database, you can pass a [URL](https://en.wikipedia.org/wiki/URL) string where the scheme is a supported driver or you can pass an `Object` with the parameters of the connection.

```js
var orm = require("orm");

orm.connect("mysql://root:password@localhost/test", function (err, db) {
    if (err) {
        console.log("Something is wrong with the connection", err);
        return;
    }

    // connected!
});
```

The callback is only called when the connection is done successfully (or unsuccessfully). You can avoid passing a callback and listen for the `connect` event if you prefer.

```js
var orm = require("orm");
var db  = orm.connect("mysql://root:password@localhost/test");

orm.on("connect", function (err) {
    if (err) {
        console.log("Something is wrong with the connection", err);
        return;
    }

    // connected!
});
```

The connection URL has the following syntax: `driver://username:password@hostname/database?option1=value1&option2=value2..`

Valid options are:

- `debug` (default: **false**): prints queries to console;
- `pool` (default: **false**): manages a connection pool (only for `mysql` and `postgres`) using built-in driver pool;
- `strdates` (default: **false**): saves dates as strings (only for `sqlite`).