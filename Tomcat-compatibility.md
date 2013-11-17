Oppidum currently runs with eXist-DB that runs out of the box with a Jetty web application container. It is possible to run eXist-DB, and consequently Oppidum, with Tomcat, in which case we have noticed a few differences that require to write carefully your code. This page reports the differences we have noted so far (with eXist-DB 1.4.x).

Let us know if you have some solutions or if the information below is not exact.

### xsl:include with relative paths breaks URLRewriteFilter

For instance an XSLT file containing `<xsl:include href="../../lib/search.xsl"/>` will cause a Tomcat execution error. Note that it is not the case if the URL does not starts with `..`.

As a fix Oppidum installer module supports a `<fix-xsl-import collection="parent collection" file="file name of xsl file with relative xsl:include" base="application collection"/>` which runs a post-installation function that replaces the `<xsl:include>` element by the content of the included XSL file.

Reported on eXist 1.4.1 and 1.4.3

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

## Calling transform:transform(...) function from XQuery

It seems calling the transform function to apply an XSLT transformation that is stored inside the database from an XQuery script stylesheet does not work under Tomcat (tested with eXist 1.4.3).

_To be confirmed_






