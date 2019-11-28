The rule of thumb is to manage all the XQuery controller logic in a single call to `restmap:route`

Conventions :

* restmap:route catches exceptions to interrupt request rendering (e.g. access permission denied)
* `*` pre-routing function called before calling the mapped target function, useful for access control
* `$in` map containing decoded database entities for the request
* `$data` submitted XML document (POST only)

Synopsis (for GET / POST operations)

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
          'POST' : function ($in, $data) { ... POST... }
        }
      )

The local:access-control function checks the decoded parameters (could be database entities read using the query string parameters) and throws an exception in case of no access.

The 'some' and 'other' parameters are available in the 'GET' / 'POST' anonymous function as `$in?some` and `$in?other`. The submitted XML document is available in the 'POST' anonymous function as `$data`.

