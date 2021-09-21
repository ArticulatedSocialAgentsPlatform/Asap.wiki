## Quick start: try out the AsapRealizerDemo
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

## Using different AsapRealizer configurations
AsapRealizer provides an XML specification system (see also VirtualHumanLoader) that can be used to flexibly configure most of its properties (e.g. middleware connection, TTS properties, user interfaces to be shown, graphical embodiments, engines (for e.g. facial animation, speech, animation, audio, etc) to be used). Several examples are provided in the resource dir. By default the demo uses the asaparmandia.xml specification. 

You can select a different configuration using:
```
ant run -Drun.argline="specname.xml"
```
where "specname.xml" is your specification, which must be located on the classpath (e.g. in the resource dir). 

## Sending BML through code
Use
```
AsapVirtualHuman vh = ee.loadVirtualHuman("humanoid", "", spec, "AsapRealizer demo");
RealizerPort realizerPort = vh.getRealizerPort();
realizerPort.performBML("<bml ... </bml>"); 
```
to send BML to AsapRealizer using Java.

Using
```
realizerPort.addListener(...
```
you can add a listener for BML feedback.

You can also send BML using one of the supported middleware platforms, or hook up your own middleware for this (see MiddleWareConnection).

## How to continue from here?
You can now try out and get familiar with BML control of your avatar. You can create a copy of this project to create your own AsapRealizer application. When this first example project is working, you might want to read into how to configure AsapRealizer using the VirtualHumanLoader XML configuration files, you might start to read up on the setup and use of the BuildSystem, or you might want to figure out how to use these projects in Eclipse (see UsingAsapRealizerInEclipse).

*A note on resources*-- If you want to play around with your own resources, changing some of the default settings and gesture repertoire of the avatar, read the documentation on UsingResources.