# Welcome to the Oppidum wiki!

We will develop Oppidum roadmap here. Some efforts are under way to publish a [documentation](http://ssire.github.com/oppidum/docs/toc.html). For an introduction to Oppidum you can read the [XML London article](http://www.oppidoc.fr/articles/xml-london) and watch the corresponding [slides](http://fr.slideshare.net/stsire/small-data-in-the-large-with-oppidum).

Oppidum contains several parts :

* a core library that performs request analysis and pipeline generation
* a few utilities that provide some minimal [[API|API]] available inside a few XQuery modules to interact with the byproducts of the pipeline generator and to support web application design patterns (template driven page generation, CSS/JS skinning, error/message handling, data mapping of resources into the database, application installation, etc.)
* some XQuery and XSLT pre-defined models, actions or views to be used in applications 

## Versions

* Oppidum 1 : branch [oppidum-1](https://github.com/ssire/oppidum/tree/oppidum-1) to be used with **eXist-1.4.3**, no longer developed (last commit June 2016)
* Oppidum 2 : branch [master](https://github.com/ssire/oppidum) (current stable release ) and development branch [devel](https://github.com/ssire/oppidum/tree/devel), to be used with **eXist-2.x**, **eXist-3.x** and **eXist-4.x**
* [[Oppidum 3]] : no branch yet, next major released in discussion
* branch [feature/deprecated-removal](https://github.com/ssire/oppidum/tree/feature/deprecated-removal) to be used with [fusiondb](https://fusiondb.com/) (you must also edit scripts/bootstrap.sh and replace `../../../../bin/client.sh` with `../../../../../bin/client.sh` with two more dots)

## Notes

* [[eXist-DB installation notes|exist-db-installation-notes]] with suggestions to ease your life 
* [[eXist-DB exploitation notes|exist-db-exploitation-notes]] with suggestions to ease your life to maintain applications in production 
* How to internationalize an application written with Oppidum ? You can proceed in three different steps: [[internalionalize the user interface|User-Interface-i18n]], [[internationalize the content|Content-i18n]], [[internationalize the URLs|Url-i18n]]
* Differences in hosting the application code inside [[file system vs. database|File-System-vs-Database]] 
* [[Tomcat compatibility]]
* How to use [[Schema Validation]] with eXist-DB
* [[Migration|Migration-to-eXist-2.x]] from eXist-1.4.x to eXist-2.x
* some [[Oddities|eXist-DB oddities]] you could bump into while developing with eXist-DB

## Extras resources

Some pages we found useful to learn / develop with XQuery / XSLT 

* List of [standard statements](http://en.wikibooks.org/wiki/XQuery/eXist_Crib_sheet) to put inside an XQuery script
* [Chapter 17 of the XML Bible, Second Edition : XSL Transformations](http://www2.informatik.hu-berlin.de/~xing/Lib/bible-ch17.html)
* [XQuery 3.0 features](http://docs.basex.org/wiki/XQuery_3.0)

## Sandbox

* a modest [[REST route mapper]] proposition to harmonize XQuery controller coding style

## Gists at your own discretion

* [date manipulation functions](https://gist.github.com/ssire/5195019#file-gistfile1-xquery)
* [CSV to XML conversion](https://gist.github.com/anonymous/82726cc4b43b4347c82019474634b045)