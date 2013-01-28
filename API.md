Oppidum quick API overview

The API is composed of a set of XQuery functions available in different module files that compose the Oppidum library (inside the `lib` folder). These functions are meant to be called from `controller.xql`, `epilogue.xql` and from your application XQuery scripts that serves as model (i.e. first pipeline step in all your page pipelines).

## Currently defined

### Module `"http://oppidoc.com/oppidum/util"`

Usage:

    import module namespace oppidum = "http://oppidoc.com/oppidum/util" at "../oppidum/lib/util.xqm";

#### Command accessors

oppidum:get-command () 
: replaces request:get-attribute('oppidum.command') for portability

oppidum:path-to-ref ()
: returns a document URI to the reference resource

oppidum:path-to-ref-col ()
: returns a collection URI to the reference collection

oppidum:path-to-config ( $fn as xs:string? )
: returns a document URI to the $fn resource inside the application configuration collection, or a collection URI to the application configuration collection if $fn is empty

oppidum:get-resource ( $cmd as element() )
: returns the `resource` element representing the target resource in the command, it corresponds either to an `item` or an `collection` element into the mapping 

oppidum:get-epilogue ( $cmd as element() )
: returns the name of the mesh to render the epilogue or the empty sequence

#### Pipeline manipulation

oppidum:redirect( $url as xs:string )
: instructs Oppidum to send a redirection to the browser to the given URL, note that for this to work the current pipeline must be processed by the epilogue (i.e. it must have an epilogue defined); this will cancel mesh rendering

oppidum:throw-error( $err-type as xs:string, $err-clue as xs:string? )
: uses the error configuration resource to return an error, not that if the current pipeline is a full pipeline with an epilogue the error will be added to the flash; in all cases the error is returned as an `error` element; note also that currently throw-error will not interrupt the pipeline processing, thus if there is an XSLT view after the model that threw the error, it should handle the `error` element

### Module `"http://oppidoc.com/oppidum/epilogue"`

Usage:

    import module namespace epilogue = "http://oppidoc.com/oppidum/epilogue" at "../oppidum/lib/epilogue.xqm";

To be imported from `epilogue.xql`

### Module `"http://oppidoc.com/oppidum/skin"`

Usage:

    import module namespace skin = "http://oppidoc.com/oppidum/skin" at "../oppidum/lib/skin.xqm";

To be imported from `epilogue.xql`

skin:gen-skin( $pkg as xs:string, $mesh as xs:string?, $skin as xs:string? )

### Module `"http://oppidoc.com/oppidum/pipeline"`

Usage:

    import module namespace gen = "http://oppidoc.com/oppidum/generator" at "../oppidum/lib/pipeline.xqm";

To be imported from `controller.xql`

gen:process(
  $root as xs:string, $prefix as xs:string, $controller as xs:string, $path as xs:string, 
  $lang as xs:string, $debug as xs:boolean,
  $access as element(), $actions as element(), $mapping as element() )

## Proposals for new methods

### Module `"http://oppidoc.com/oppidum/util"`

oppidum:path-in-ref-col-or-config ( $name as xs:string )
: returns the document URI for $name resource looking first in the reference collection and as a fallback in the config collection of the application 

