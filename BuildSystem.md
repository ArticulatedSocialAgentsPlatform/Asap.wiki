[[PageOutline(2-3)]]
# The ANT based build system
The modules in Asap are dependent on many external and internal libraries, sometimes in different versions. Furthermore, each machine (32bit, 64bit, mac, windows, linux) may require its own version of a specific library. The build system was created to:
 * collect all dependent external libraries, and all internal releases, in a structured repository that allows to keep track of versions and dependencies
 * allow one to resolve, from this structured repository, exactly those versions of dependent libraries that are required for your project, on your machine and your operating system
 * make it easy to release new versions of our own modules
 * make it easy to use, in module A, the current latest compile of module B, instead of the released version of module B
 * make all this functionality available for multiple programming languages (java, python, c++) in a unified manner

## On the build system
 * BuildPhilosophy
 * VersionNumbering

## Getting Started
 * BuildQuickStart
 * UseCases

== IDE integration
 * [[UsingAsapRealizerInEclipse|Eclipse]]
 * [[UsingTheBuildSystemInNetBeans|NetBeans]]
 * [[UsingTheBuildSystemInIntelliJ|IntelliJ]]

## More
Detailed explanation of the build system is still being written. For specific questions, ask below.

[[ViewTopic()]]