# Call for features

The goal of this page is to propose evolutions for the next Oppidum major release. Some of the propositions will be discussed in related issues tagged with the [Oppidum 3 milestones](https://github.com/ssire/oppidum/milestone/1).

* JS libraries drop off : Oppidum will no longer embark third part Javascript libraries for distribution (AXEL and AXEL-FORMS), if you need these libraries you should copy them directly to your application
* controllers drop off : Oppidum should no longer embark generic purpose controllers for writing applications (as in _actions_ or _models_ folders), only exceptions will be the controllers used for the basic IDE (which may itself be detached from Oppidum itself in the future)
* XAR packaging : Oppidum should contain a build.xml file to be package-able as a XAR distribution (with Ant?)

Depending on the final choice of features, Oppidum 3 may or may not be backward-compatible with Oppidum 2.