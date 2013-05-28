This page discusses issues involved by the internationalization of URLs in applications made with Oppidum.

This is supported through the recently introduced site's level `languages` and `default` attributes (e.g. `languages="en fr"` and default=`fr` for an application supporting `fr` and `en` variants and where non localized URLs are in French).

## Multilingual URL naming scheme

The choice of a multilingual URL naming scheme should take into account:

1. cache-ability : to allow different representations of the same resource in different languages to be cached
2. search engine friendliness : to allow search engine to present search results in the proper language
3. usability : not to confuse users

The first (and potentially) second criteria exclude the solution consisting of storing the language in the session (for instance using a `?lang=XX` parameter to switch language).

The second criteria (which is discussed [here](http://googlewebmastercentral.blogspot.fr/2010/03/working-with-multilingual-websites.html)) lead to select a multilingual URL naming scheme where the language is explicit.

The simple solution supported by Oppidum is to use a two-letters code segment starting every URL. Eventually there is the freedom to support a default language with the URL set not starting with a two-letters segment.

## Vocabulary

A **non-localized URL** is a URL w/o language code in it (currently we do not take into account domains) such as [www.oppidoc.fr/accueil](http://www.oppidoc.fr/accueil). The corresponding resource should be served in the default language of the application or redirected to a localized one.

A **localized URL** is a URL w an explicit language code in it such as [www.oppidoc.fr/en/accueil](http://www.oppidoc.fr/en/accueil) for the English version of the same resource as above.

If the application supports a non-localized version of URLs we say that it supports a default language. This is the case when the mapping `site` element defines a `default` attribute in addition to the `languages` attribute.

## Impact on links to local page generation

Following the above URL naming scheme, every non relative local URL (i.e. starting with '/') must be localized. We see two approaches:

1. direct generation of a correct URL
2. post-processing of HTML output to localize every non relative local URL

One inconvenient of the second approach is to protect the language switching menu from post-processing (since that's the only place where there should be a local URL not using the current language).

Oppidum preferred solution is to directly generating the correct URL. This is quite simple as the current language prefix is automatically included into the command `base-url` prefix (i.e. `$cmd/@base-url` or `$xslt.base-url`) which is used to generate non relative local URLs in model and view scripts. So that should be transparent. 

## Impact on static link generation

If you are using a convention such as all URLs staring with `/static/` should be served by a proxy in production, then you must be careful not to generate the language code in front of it (unless your proxy is correctly configured). 

This makes sense if the static resource are not localized (e.g. CSS or Javascript). Currently that is the choice of Oppidum skin module that does not localize static URL (see `epilogue:make-static-base-url-for` function in `lib/epilogue.xqm` module).

## Web site landing page and language selection

In Oppidum's application architecture the entry URL (root path `/`) redirects to a resource targeted by the  `startref` attribute of the mapping `site` element. This redirection is built-in the `gen:process` method.

Different strategies are possible when a request arrives for the root path : 

1. select the default application's language if it supports a default language w/o URL language code
2. select a language from the list (for instance the first in the list of supported language) and redirect to the localized URL for that language if the application does not support a default language
3. use browser's preferred language and apply either strategy 1 or 2

Note that this automatic language routing is possible only on the root path. For instance the strategy 3 would be dangerous on any other landing page since that would suppose to maintain user's current language  somewhere (e.g. in a session) to avoid canceling a post-entry language change.

## Localization function 

The right place to extract the current language is in the `controller.xql` function. Basically you have to extract the current language to pass it to the `gen:process` function. For that purpose you can use the Oppidum mapping's multilingual attributes (`languages` for supported language and `default` for optional default language). That function will probably be integrated directly into Oppidum in future versions.

See a sample https://gist.github.com/ssire/5663174

## Generating the language selection menu

_To be copied from the Oppidum tutorial when it will be internationalized_

## Generating the language selection menu (abandoned legacy solution)

_NOTE: we keep this paragraph only for historical reason since that solution has been tested but rejected_

In case your are using a site:localize typeswitch function to rewrite all local absolute `href` and `action` links (starting with '/') to inject the 2-letters language code (e.g. `fr/`) when targeting a secondary language it may be tricky to generate the link that return to the default language (the one without the two-letters code path prefix). 

One solution consist in generating a relative URL in that case so that it won't be rewritten. See https://gist.github.com/ssire/5645753