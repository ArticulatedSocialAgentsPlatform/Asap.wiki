Currently there are two possibilities to build your project. We recommend only to use one of it and not both because they aren't compatible.

## Building with Eclipse

If you develop your project with Eclipse you can build everything via the Eclipse build tool. 

1. Call `ant resolveAll` to get all dependent libraries mentioned in the build.properties.
2. Import your project into Eclipse
3. Add all dependent libraries into the Eclipse class path.
4. Build your project with Eclipse.

## Building via shell

If you prefer to build your project via command prompt, you can do this with ant and the provided build system hmibuild. One of the great advantages of this system is that it allows you to easily deploy your application on various operating systems for 32bit and 64bit machines. 

1. If your are building your project the first time. Do the following steps, which will remove all build files and dependent libraries and downloads all libraries again.

  ```
  ant clear
  ant resolveAll
  ```

  This step only needs to be done if you created your project recently or want to clear up your project.

2. Compile all dependent projects by calling the following prompt in the root directory of your project.

  ```
  ant compileList
  ```

3. Run your project.

