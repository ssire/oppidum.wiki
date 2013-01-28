Oppidum quick API overview

## Currently defined

### Module `"http://oppidoc.com/oppidum/util"`

oppidum:get-command () 
: replaces request:get-attribute('oppidum.command') 

#### Command accessors

oppidum:path-to-ref ()

oppidum:path-to-ref-col ()

oppidum:path-to-config ( $fn as xs:string? )

oppidum:get-resource ( $cmd as element() )

oppidum:get-epilogue ( $cmd as element() )

#### Pipeline manipulation

oppidum:redirect( $url as xs:string )

oppidum:throw-error( $err-type as xs:string, $err-clue as xs:string? )

### Module `"http://oppidoc.com/oppidum/epilogue"`

To be imported from `epilogue.xql`

### Module `"http://oppidoc.com/oppidum/skin"`

To be imported from `epilogue.xql`

skin:gen-skin( $pkg as xs:string, $mesh as xs:string?, $skin as xs:string? )

### Module `"http://oppidoc.com/oppidum/skin"`

To be imported from `epilogue.xql`

gen:process(
  $root as xs:string, $prefix as xs:string, $controller as xs:string, $path as xs:string, 
  $lang as xs:string, $debug as xs:boolean,
  $access as element(), $actions as element(), $mapping as element() )

## Proposals

### Module `"http://oppidoc.com/oppidum/util"`

oppidum:path-in-ref-col-or-config ( $name as xs:string )
: returns the document URI for $name resource looking first in the reference collection and as a fallback in the config collection of the application 

