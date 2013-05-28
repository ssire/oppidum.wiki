Oppidum currently runs with eXist-DB that runs out of the box with a Jetty web application container. It is possible to run eXist-DB, and consequently Oppidum, with Tomcat, in which case we have noticed a few differences that require to write carefully your code. This page reports the differences we have noted so far (with eXist-DB 1.4.x).

Let us know if you have some solutions or if the information below is not exact.

## XSLT document() function not functional

We raised this [issue](http://exist-open.markmail.org/thread/4t7uynsr2vnf675g) on eXist-DB mailing-list without any answer so far.

The alternative solution with Oppidum is to read all the data that would be accessed with the `document()` function in the XSLT view in the XQuery model step.

## Cookies

When invoking `response:set-cookie()` from a Tomcat container, the Cookie string value available in the browser is surrounded with a pair of double-quotes. 

So for instance, using the jQuery Cookie module by Klaus Hartl, if calling response:set-cookie('foo', 'bar') in the server, client Javascript code `$.cookie('foo')` would return the string `"bar"` instead of just `bar`, the following function can be used for clean up :

    function getCookieValue(name) {
      var res = $.cookie(name);
      if (typeof res === 'string') {
        if (res.charAt(0) === '"') {
          res = res.replace(/"/g,'');
        }
      }
      return res;
    }









