## Content
- [Directory Layout](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Build-Structure#directory-layout-)
- [Setting up build files](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Build-Structure#setting-up-build-files-)
- [Using ant and build.properties file](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Build-Structure#using-ant-and-buildproperties-file-)

---

### Directory Layout [^](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Build-Structure#content)

```
projectname/build.xml              (ant build file)
projectname/build.properties       (build properties)
projectname/ivy.xml                (specification of dependencies)
projectname/src                    (source directory)
projectname/generatedsrc           (source directory of source code generation tools (e.g. protoc))
projectname/lib                    (directory of resolved jars (auto filled, do not add custom libraries here))
projectname/lib.local              (directory for custom libraries)
projectname/resource               (directory for data resources)
projectname/privateprops           (private properties, e.g. selected main class)
projectname/build                  (compiled files)
projectname/dist                   (distribution of your project, e.g. .jar, .zip)
projectname/docs                   (documentation directory)
projectname/test                   (test directory)
projectname/test/ivy.xml           (specification of dependencies for testing)
projectname/test/src               (test source directory)
projectname/test/lib               (directory of resolved jars (auto filled, do not add custom libraries here))
projectname/test/resource          (test specific data)
```

### Setting up build files [^](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Build-Structure#content)
To use the build system provided by the hmibuild project with your own project, you will need to set up a `build.xml`, `build.properties` and `ivy.xml` file. _The following file examples are excerpts out of the AsapExamples repository. _

1. Setting up a `build.xml`

  The `build.xml` file contains the project name and normally simply refers to the default build.xml in hmibuild.

  ```
  <?xml version="1.0" encoding="UTF-8"?>
  <project name="AsapExamples"  default="run">
    <import file="../../hmibuild/build.xml" />
  </project>
  ```

2. Setting up a `build.properties`
 
  The `build.properties` file specifies several build and run options for the project. The rebuild list is shortened to visualize its usage. 

  ```
  language=java
  publish.resolver=asap.repository
  resolve.status=beta
 
  junit.include= **/*Test.class
  junit.exclude= **/Abstract*.class
  run.jvmargs= -Dlogback.configurationFile=LogbackConfigs/warnlogstdout.xml

  rebuild.list=AsapRealizer/BMLAdapters/AsapRealizerPort/java, AsapRealizer/AsapBML
  ```

  A list of all available variables for the `build.properties` file can be found [here](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Creating-Build-Properties)

3. Setting up an `ivy.xml` file:
 
  This file specifies all library dependencies for your project. This again is only an excerpt.

  ```
<ivy-module version="2.0">
  <info organisation="AsapExamples" module="AsapExamples"/>
  <configurations>
    <include file="${ivy.settings.dir}/configurations.xml"/>
  </configurations>
  <dependencies>
    <dependency org="HMI"    name="HmiEnvironmentBase"   rev="latest.${resolve.status}"/>    
    <dependency org="Asap"   name="AsapRealizer"         rev="latest.${resolve.status}"/>
    <dependency org="slf4j"  name="slf4j-api"            rev="latest.release"/>        
  </dependencies>
</ivy-module>
  ```

  * `rev="latest.release"` means: _resolve the latest version of this external library_
  * `rev="latest.${resolve.status}"` means: _resolve the latest version of this library of `${resolve.status}`. This is set in the build.properties file with the valid values beta (daily release) and release (stable version)._

  A full list of available external libraries and Hmi libraries can be found [here](http://hmirepo.ewi.utwente.nl/).
  
  Asap's library names and jars can be found [here](http://asap-project.ewi.utwente.nl/repo/).

### Using ant and build.properties file [^](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Build-Structure#content)

_Use the following commands in the root directory of your project._

- **Resolving dependencies**
  
  Dependencies are resolved from
  - the local.lib directory of a project
  - the local repository directory of a project (can be set up in its repository directory)
  - the repositories in [http://asap-project.org/repo/] and [http://hmirepo.ewi.utwente.nl/]

  by using one of the following commands:

  ```
  ant resolve <lib_name>    # resolves the named library
  ant resolveAll            # resolves all known dependent libraries
  ```

  Be aware that `ant resolve` will empty the lib directory, so it is recommended to use lib.local to store local libraries instead. Local resources are, by convention, stored in a projects resource directory.

- **Running and compiling against released versions**
  - default:

    ```
    ant resolve     # collects all dependent libraries
    ant main        # set the class that is to be run
    ant run         # compiles and runs the project
    ```
  - selecting a main class without running ant main
    
    ```
    ant run -Drun.main.class="package.MainClass"
    ```
  - Using runtime parameters. `runtimeparams` is a space seperated list of runtime arguments that are passed to your Java program.
    
    ```
    ant runt -Drun.argline="runtimeparams"
    ```
    

- **Testing**
  - compiling and running test cases

    ```
    ant junit 
    ant junitreport   # generates a html report in the `test/report` directory
    ```

- **Finding project dependencies**
  
  ```
  ant ivyreport 
  ```

  creates a html file in the build directory that lists all dependencies of the project.

- **Running and compiling against source code (not recommended)**
  
  You can run and compile your project against the source code of other projects. Therefore define the projects source dependencies using the `rebuild.list` parameter in the `build.properties` of your project, e.g.:
  
  ```
  rebuild.list=AsapRealizer/AsapBML, AsapRealizer/Engines/Animation/AnimationEngine 
  ```

  Now build your project as follows:
  
  ```
  ant resolveAll   # get all dependencies
  ant compileList  # compile dependent modules
  ant main         # select main class
  ant run          # compile and run project
  ```