You can have a look at this [Stack overflow question](http://stackoverflow.com/questions/24933318/migration-from-exist-db-1-4-x-to-2-x)

Some other differences we found : 

* `request:get-data()` now returns a `document-node()`, which cannot be passed as an `element()` in a function call
* deprecated function `xdb:collection-exists()` must be replaced by `xdb:collection-available()`
* function `xdb:exists-user()` must be replaced by `sm:user-exists()` but that later one cannot be called as guest user
* function `request:parameter-names()` must be replaced by `request:get-parameter-names()`

Some differences in URL rewriting that seems to be re-entrant when generating a `<forward url="path/to/static/resource">` to a static resource file (i.e. everything not Xquery). As a consequence you must explicitly also handle the "path/to/static/resource" path in your `controller.xql` to generate an `<ignore>` element to statically serve it.



