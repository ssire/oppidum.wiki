# Oppidum 3 roadmap

This page is to propose the evolutions planned for Oppidum next major release :

* JS libraries drop off : Oppidum will no longer embark third part Javascript libraries for distribution (AXEL and AXEL-FORMS), if you need these libraries you should copy them directly to your application
* controllers drop off : Oppidum should no longer embark generic purpose controllers for writing applications (as in _actions_ or _models_ folders), only exceptions will be the controllers used for the basic IDE (which may itself be detached from Oppidum itself in the future)
* XAR packaging : Oppidum should contain a build.xml file to be package-able as a XAR distribution (with Ant?)

Depending on the final choice of features, Oppidum 3 may or may not be backward-compatible with Oppidum 2.