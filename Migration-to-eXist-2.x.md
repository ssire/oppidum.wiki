You can have a look at this [Stack overflow question](http://stackoverflow.com/questions/24933318/migration-from-exist-db-1-4-x-to-2-x)

Some other differences we found :+1: 

* ''request:get-data()'' now returns a ''document-node()'', which cannot be passed as an ''element()'' in a function call !
* deprecated function''xdb:collection-exists()'' must be replaced with ''xdb:collection-available()''

