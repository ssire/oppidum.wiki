The choice of a multilingual URL naming scheme should take into account:

- cache-ability : to allow different representations of the same resource in different languages to be cached
- search engine friendliness : to allow search engine to present search results in the proper language
- usability : not to confuse users

A quick-and-dirty solution could be to 


The multilingual URL naming scheme has an impact on the code used to generate local URLs in the whole application. In this respect we see two approaches:

- in-place generation of a correct URL
- post-processing of HTML output to localize every local URL (i.e. URLs starting with '/')

A special care must be taken to generate the language switching URLs in the language menu (since that's the only place where there should be a local URL not using the current language).

##Generating the language selection menu

If using a site:localize typeswitch function to rewrite all absolute `href` and `action` links (starting with '/') to inject the 2-letters language code (e.g. `fr/`) when targeting a secondary language it may be tricky to generate the link that return to the default language (the one without the two-letters code path prefix).

One solution consist in generating a relative URL in that case so that it won't be rewritten. 

See https://gist.github.com/ssire/5645753