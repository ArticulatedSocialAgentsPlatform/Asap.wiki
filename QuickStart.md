1. Prepare your system as described in the [ReccommendedSystemSetup](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/System-Setup)
2. Create a top level directory and clone the following repositories in this directory:
  - [AsapExamples](https://github.com/ArticulatedSocialAgentsPlatform/AsapExamples)
  - [hmibuild](https://github.com/ArticulatedSocialAgentsPlatform/hmibuild)
3. To try out the AsapRealizer Example go to the AsapExamples folder and follow the commands:
  
  ```
  ant resolve    # gets all dependencies
  ant main       # select AsapRealizerDemo by pressing enter
  ant
  ```

  You should see three different Java windows, one with the graphical environment in with the Armandia avatar is shown and one in which some default BML examples can be selected or custom BML can be tried out. The third windows visualizes the timing of the choosen BML. Here you can see what happens in the schedular and on the pegboard. 

 The AsapRealizer supports BML 1.0. See [BML](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Supported-BML) for a recent list of supported BML 1.0 features and the BML extensions provided by AsapRealizer.
4. (optional) Create a `hmi.build.properties` file in your home directory and add the following line:

  ```
  ivycleanbeforeresolve=false
  ```

  By default, resolve cleans the ivy cache before resolving, so that all libraries are downloaded from the repository when resolving, including the ones already available in the lib directory. By adding the mentioned code line in your `~/hmi.build.properties` this behavior will be suppressed.

  Unfortunately this might lead to libraries not being resolved correctly. If this problem occurs you can fix this with the following code. Do this before resolving.

  ```
  ant ivyclean
  ```


  