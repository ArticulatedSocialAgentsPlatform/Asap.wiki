### Directory Layout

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

### Setting up build files
To use the build system provided by the hmibuild project with your own project, you will need to set up a `build.xml`, `build.properties` and `ivy.xml` file. _The following file examples are out of the AsapExamples repositoy._

1. Setting up a `build.xml`

  The `build.xml` file contains the project name and normally simply refers to the default build.xml in hmibuild.

  ```
  <?xml version="1.0" encoding="UTF-8"?>
  <project name="AsapExamples"  default="run">
    <import file="../../hmibuild/build.xml" />
  </project>
  ```

2. Setting up a `build.properties`
 
  The `build.properties` file specifies several build and run options for the project. The rebuild list is shortened to visualize its usage. For the whole list look at the build.properties in the AsapExamples repository. 

  ```
  language=java
  publish.resolver=asap.repository
  resolve.status=beta
 
  junit.include= **/*Test.class
  junit.exclude= **/Abstract*.class
  run.jvmargs= -Dlogback.configurationFile=LogbackConfigs/warnlogstdout.xml

  rebuild.list=AsapRealizer/BMLAdapters/AsapRealizerPort/java, AsapRealizer/AsapBML
  ```