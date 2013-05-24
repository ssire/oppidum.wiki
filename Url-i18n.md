To be written

##Generating the language selection menu

If using a site:localize typeswitch function to rewrite all absolute `href` and `action` links (starting with '/') to inject the 2-letters language code (e.g. `fr/`) when targeting a secondary language it may be tricky to generate the link that return to the default language (the one without the two-letters code path prefix).

One solution consist in generating a relative URL in that case so that it won't be rewritten. 

See https://gist.github.com/ssire/5645753