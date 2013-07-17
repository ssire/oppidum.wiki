## Purpose

We recommend to start web application development by writing a schema of the application data. The ideal case would be to have a schema for the full database, this can serve for : 

* debugging while in development to detect bugs in 
  * XTiger XML template that would generate invalid data
  * XQuery scripts that would corrupt database when updating
* maintaining database integrity (in production)

XQuery 1.0 provides language constructs to use schema definitions directly from within XQuery scripts (the _import schema_ and the _validate_ constructs). However these are not supported by eXist-DB (see [supported features](http://exist-db.org/exist/apps/doc/xquery.xml)) :

> Schema-related Features (validate and import schema). eXist-db's XQuery processor does currently not support the schema import and schema validation features defined as optional in the XQuery specification. The database does not store type information along with the nodes. It therefore cannot know the typed value of a node and has to assume xs:untypedAtomic. This is the behaviour defined by the XQuery specification.

and also 

> eXist-db does not support specifying a data type in an element or attribute test. The node test element(test-node) is supported, but the test element(test-node, xs:integer) will result in a syntax error.

> eXist-db does nevertheless support strong typing whenever the expected type of an expression, a function argument or function return value is explicitly specified or can be known otherwise. eXist-db is not lax about type checks.

## State of the art with eXist-DB

According to [eXist-DB documentation](http://exist-db.org/exist/apps/doc/validation.xml) you can do :

* implicit validation : with proper `conf.xml` and `collection.xconf` configuration documents can be automatically validated when added or updated into the DB (it requires to configure a catalogue file in WEB-INF to correctly match document namespaces with xsd schemas)
    * invalid document are rejected (which triggers an error and breaks the running pipeline)
    * note that your documents must have an associated namespace to find the schema definition that applies to it (this applies to xsd schemas)
* explicit validation : using one of 3 Java libraries to validate against a schema, jaxv (xsd), jaxp (xsd and dtd), and jing (supporting almost all grammar formats), e.g. `validation:jaxv-report($doc, $grammar)`

## Limitations

There does not seem to be a mechanism to validate the full database (or at least at a collection and sub-collections level) against a schema.

## Solution

This is an untested solution. Any suggestion welcome.

1. copy your application schema inside your application configuration collection
2. use `fn:collection` (or a custom function) to wrap all your application data collection into a root node
3. use explicit eXist-DB API to validate the resulting document

Example (with application _my-app_ using Oppidum data mapping conventions) :

    let $grammar := fn:document('/db/www/my-app/config/schema.xsd')
    let $db := <FullData>{fn:collection('/db/sites/my-app')}</FullData>
    return validate:jaxv-report($db, $grammar)

You can check this for instance while _testing_ your application in _development mode_.

### Issues 

There does not seem to be any way to control the order in which collections content will be serialized by `fn:collection`. Thus you must take that into account for writing a schema that does no impose any order on the elements which are split between different collections or different files within a collection when mapping data. Note that alternatively you can write a more explicit serialization function to recreate an intended order.

## References

* mailing list contribution about [document validation](http://markmail.org/thread/ahje6t523eqfmmig)
* mailing list contribution about [uniqueness](http://exist-open.markmail.org/thread/ysm37zej2rc3ok2t)
* mailing list contribution about [key/keyref](http://markmail.org/message/y7ve6fxvlwqcv5bz)



