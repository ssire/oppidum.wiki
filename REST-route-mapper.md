The rule of thumb is to manage all the XQuery controller logic in a single call to `restmap:route`

## Conventions

* restmap:route catches exceptions to interrupt request rendering (e.g. access permission denied)
* `*` pre-routing function called before calling the mapped target function, useful for access control
* `$in` map containing decoded database entities for the request and any other decoded parameter
* `$data` submitted XML document (POST only)

## Synopsis (for GET / POST operations)

    declare function local:access-control( $in ) {
      if (empty($in?some)) 
        then oppidum:throw-exception('NOT-FOUND', ())
        else ()
    };
    
    let $in := map {
      'some' : ...thing...
      'other' : ...thing....
      }
    return
      $in =>
      restmap:route(
        map {
          '*' : local:access-control(?),
          'GET' : function ($in) { ...manage GET... },
          'POST' : function ($in, $data) { ...POST... }
        }
      )

The local:access-control function checks the decoded parameters (could be database entities read using the query string parameters) and throws an exception in case of no access.

The 'some' and 'other' parameters are available in the 'GET' / 'POST' anonymous function as `$in?some` and `$in?other`. The submitted XML document is available in the 'POST' anonymous function as `$data`.

## Route expressions

restmap executes the pre-routing function, then it picks up the first matching route and executes its anonymous function (so the routes declaration order is significant)

* `*` pre-processing function (e.g. access control), throws exception to interrupt handling
* `GET`, `POST`, `PUT`, `DELETE` specific HTTP method
* `/some/path` any query string ending in `/some/path` (independently of the HTTP method)
* `GET /some/path`any query string ending in `/some/path` with the specific HTTP method 
* `POST<Move>` any POST request with a payload with a `Move` root element
* `/some/:entity_id[event]/path` any query string ending with 3 segments, the second one being used to extract a database entity `event`to be stored in `$in?event` (e.g. `/events/123/stats`)
* `$` post-processing function (e.g. templating) that gets a second $out parameter with the output of the selected request handling function

The route expressions categories can be combined to create new ones (e.g. `POST<Article> /some/path`)
 
nb: we could add a route for post-treatment (e.g. to change response MIME Type, encoding, filter output, etc.) 

## Variants

### Express style

An [Express](https://expressjs.com/fr/) like syntax is also available to implement each HTTP verb through a single method :

    $in =>
    restmap:get(
      map { ... }
      ),
    $in =>
    restmap:post(
      map { ... }
      )

### Introducing an oppidum's request helper

Version 1 : using a tokenized 'path' key for indexical access to path segments

    let $req := oppidum:get-request()
    let $in := map {
      (: decodes /form/:event-no/..  :)
      'event-def' : database:get-entity($req, 'event', $req?path[2]),
      'event-stats' : database:get-facet($req, 'stats', $req?path[2])
    }
    return
      $in => 
      restmap:get( 
        map {
         '*' : local:check-access(?),
         '/form/*/stats/persons/age'         : local:get-age-stats(?),
         '/form/*/stats/persons/nationality' : local:get-nationality-stats(?),
         '$' : function ($in, $out) { <StatsResult>{ $out }</StatsResult> }     
         }
        )

Version 2 : using explicit keys for access to path segments  

    let $req := oppidum:get-request('/form/:event-no/stats/..')
    let $in := map {
      'event-def' : database:get-entity($req, 'event', $req?event-no),
      'event-stats' : database:get-facet($req, 'stats', $req?event-no)
    }
    return
      $in => 
      restmap:get( 
        map {
         '*' : local:check-access(?),
         '../persons/age'         : local:get-age-stats(?),
         '../persons/nationality' : local:get-nationality-stats(?),
         '$' : function ($in, $out) { <StatsResult>{ $out }</StatsResult> }       
        }  
      )
