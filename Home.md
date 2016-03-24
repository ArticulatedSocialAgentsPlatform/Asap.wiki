The Articulated Social Agents Platform
-------------------------------------------------------------

The Articulated Social Agents Platform (Asap) provides a collection of software modules for social robots and virtual humans jointly developed by the [Social Cognitive Systems group](https://www.techfak.uni-bielefeld.de/ags/soa/) in Bielefeld and the [Human Media Interaction group](http://hmi.ewi.utwente.nl/) in Twente. In addition to a collection of tools, we also provide the means (through middleware, architecture concepts and shared build and deployment strategies) to compose virtual human or robot applications in which the tools are embedded. Asap embeds the SAIBA architecture for behavior realization (left side of the figure) and enhances it with two essential features for fast and fluent virtual human behavior: a close bi-directional coordination between input processing and output generation, and incremental processing of both input and output.

[Image(asap\_arch.png, align=center)]

**Citing the Articulated Social Agents Platform:**

S. Kopp, H. van Welbergen, R. Yaghoubzadeh and H. Buschmeier, *An architecture for fluid real-time conversational agents: integrating incremental output generation and input processing* (2013), in: Journal on Multimodal User Interfaces

**Example Interactions and Applications**

    #html
    <iframe width="480" height="360"
    src="http://www.youtube.com/embed/2ySVuE_Lwl4">
    </iframe>

### Installation
- [Recommended System Setup](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/System-Setup)
- [QuickStart](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/QuickStart)

### General
- [Project Structure](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Project-Structure)
- [Build Structure](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Build-Structure)
- [Supported BML](https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/Supported-BML)

### Making your own project


General:

-   [HmiBuild](https://github.com/ArticulatedSocialAgentsPlatform/hmibuild): The build system jointly developed by HMI and SOA
-   [ContinuousIntegration]: Continuous integration and daily builds

Behavior Realization:

-   [AsapRealizer](https://github.com/ArticulatedSocialAgentsPlatform/AsapRealizer): A BML Realizer (=behavior generator) for incremental, fluent, multimodal interaction with a virtual human or robot.
-   [BMLRealizerTester]: A generic testing framework for BML realizers, developed jointly with [USC/ICT], [DFKI] and [AI].
-   [OpenBMLParser]: A flexible and extendable implementation for a Java [BML 1.0] parser/analyzer.

Behavior Planning:

-   [Flipper]: A simple but powerful library for specifying dialogue rules for dialogue systems, that uses XML-templates to describe the preconditions, effects and BML behaviors of these rules.

Computer Animation and Rendering:

-   [HmiRenderEnviroment]: A Java-based render and animation environment
-   [HmiPhysics]: The Java-based physical simulation framework, aimed at skeleton animation for virtual humans
-   [HmiAnimation]: the animationframework used (by default) in [AsapRealizer]
-   [OgreRenderEnvironment]: the Ogre render environment

Internal Components:

-   [SoaScript]: The package/build tool of AG SOA
-   [Ipaaca]: Middleware that implements David Schlangen's Incremental Unit architecture in a distributed fashion (over different computers and programming languages)

  [Image(asap\_arch.png, align=center)]: Image(asap_arch.png,_align=center) "wikilink"
  [HmiBuild]: BuildSystem "wikilink"
  [SoaScript]: SoaScript "wikilink"
  [Ipaaca]: Ipaaca "wikilink"
  [ContinuousIntegration]: ContinuousIntegration "wikilink"
  [AsapRealizer]: AsapRealizer "wikilink"
  [BMLRealizerTester]: http://sourceforge.net/projects/realizertester/
  [USC/ICT]: http://ict.usc.edu/
  [DFKI]: http://www.dfki.de/
  [AI]: http://aiweb.techfak.uni-bielefeld.de/
  [OpenBMLParser]: https://github.com/saiba/OpenBMLParser/wiki
  [BML 1.0]: http://www.mindmakers.org/projects/bml-1-0/wiki/Wiki
  [Flipper]: http://sourceforge.net/p/hmiflipper/
  [HmiRenderEnviroment]: HmiRenderEnviroment "wikilink"
  [HmiPhysics]: HmiPhysics "wikilink"
  [HmiAnimation]: HmiAnimation "wikilink"
  [OgreRenderEnvironment]: OgreRenderEnvironment "wikilink"
