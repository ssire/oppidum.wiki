The `mode` attribute of the application mapping defines the execution environment. Currently in `dev` mode application is hosted in the file system and in `test` or in `prod` it is supposed to be hosted inside the database (you can use the `lib/install.xqm` module to create installers for that purpose). 

We have found some differences under both execution conditions. Oppidum should make those differences transparent so that you do not care, but it may be useful to know them. If you find this is wrong please let us know. This has been tested with eXist 1.4.x versions.

## URLRewrite filter and XSLT view paths

We had some problem with relative file paths using `..` to point to XSLT files in the mapping. It seems the XSLT servlet invoked by the URLRewrite filter does not interpret them correctly under database hosting conditions.  XSLT absolute paths are okay in both file system and database condition.

The solution adopted by Oppidum (see `gen:path-to-view` in `lib/pipeline.xqm`) is to impose the `module:` prefix in front of XSLT file paths to be able to generate an absolute path for an XSLT view located inside the project _module_.

This is the reason why all XSLT view paths in an Oppidum application mapping are local paths starting from the parent folder of the application/module containing the script.

## URLRewrite filter and XQuery model paths

Absolute XQuery file paths (i.e. paths starting with the application root such as `xmldb:`) does not work under database hosting conditions. It seems those are interpreted relatively to the URL path (!).

The solution adopted by Oppidum (see `gen:path-to-model` in `lib/pipeline.xqm`) is to generate paths relative to the URL by appending `..` segments to _rewind_ the URL segments up to the application root. The generation algorithm also works with the same `module:` convention as for the XSLT view scripts.

This is the reason why all XQuery model paths in an Oppidum application mapping are local paths starting from the parent folder of the application/module containing the script.

