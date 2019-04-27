Welcome to the Calculator wiki!

This page is dedicated to the Database.js,
this App uses Qt LocalStorage, 
so I can be assured it runs on the widest selection of devices.

You must include the LocalStorage Library inside your JavaScript:

```
.import QtQuick.LocalStorage 2.0 as Storage
```

I wrote this Library to be very flexible,
I defined the var as upper case CamelCase, 
but keep in mind that in Qml JavaScript, 
the var's can not be accessed from within Qml,
so they required getters and setters, 
so I hard coded the defaults in the Source,
but can change them on the fly.

```
var DbName = "Calculator";
function getDbName() {
    return DbName;
}
function setDbName(dbName) {
    DbName = dbName;
}
```

