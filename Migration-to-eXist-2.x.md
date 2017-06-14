You can have a look at this [Stack overflow question](http://stackoverflow.com/questions/24933318/migration-from-exist-db-1-4-x-to-2-x)

Some other differences we found : 

* `request:get-data()` now returns a `document-node()`, which cannot be passed as an `element()` in a function call
* deprecated function `xdb:collection-exists()` must be replaced by `xdb:collection-available()`
* deprecated `xdb:exists-user()` must be replaced by `sm:user-exists()` but that later one cannot be called as guest user
* deprecated `xdb:create-user()` must be replaced by `sm:create-account`
* deprecated `xdb:change-user()` must be replaced by `sm:passwd` for changing a password or `sm:add-group-member` to add a user to a group or `sm:remove-group-member` to remove a user from a group
* function `request:parameter-names()` must be replaced by `request:get-parameter-names()`
* parent collection must have 'x' permission to allow guest to list or read a file inside a collection; pay attention it seems that calling `xdb:set-resource-permissions` has side effects on the parent collection when called in eXist-2.2 with decimal permissions (e.g. 492) such as removing the 'x' flag for guest on parent collection, so with eXist-22 it is advised to use `compat:set-owner-group-permissions` provided by oppidum instead
* an xquery script w/o the explicit `declare option exist:serialize "method=xml media-type=application/xml";` declaration serializes as text/html instead of application/xml by default

Some differences in URL rewriting that seems to be re-entrant when generating a `<forward url="path/to/static/resource">` to a static resource file (i.e. everything not Xquery). As a consequence you must explicitly also handle the "path/to/static/resource" path in your `controller.xql` to generate an `<ignore>` element to statically serve it.

### Some differences of XQuery level of support 

`string-join(for $s in (1, 3, 2, 4) order by $s return ( '1', '2', '3', '4' ), ' - ')`

* eXist-1.4.x returns `1 - 2 - 3 - 4 - 4 - 3 - 2 - 1 - 4 - 3 - 2 - 1 - 1 - 2 - 3 - 4`
* eXist-2.2 returns `1 - 2 - 3 - 4 - 1 - 2 - 3 - 4 - 1 - 2 - 3 - 4 - 1 - 2 - 3 - 4`

This is discussed in http://markmail.org/message/7xze252vizgwsslz 