# AsapRealizer - A BML Realizer for incremental, fluent, multimodal interaction with a virtual human or robot
AsapRealizer is a novel realizer, developed as a jointly by the [[Agents group](http://www.techfak.uni-bielefeld.de/ags/soa/|Sociable)] in Bielefeld and the [[Media Interaction group](http://hmi.ewi.utwente.nl/|Human)] in Twente. It is a fusion of our state of the art behavior realizers ACE and Elckerlyc.

AsapRealizer is a [BML 1.0](http://www.mindmakers.org/projects/bml-1-0) compliant behavior realizer for generating multimodal verbal and nonverbal behavior for virtual humans and robots. It is designed specifically to allow very fluent
interaction between the virtual human and its human interaction partner. To this end, AsapRealizer provides behavior generation elements that support incremental behavior construction (including emergent gesture co-articulation) and
interactional coordination (e.g. behavior synchrony, fluent turn taking, active listening, attentive speaking). Animation in AsapRealizer is generated using a mix between the precise temporal and spatial control offered by procedural motion and the naturalness of physical simulation.\\

== Citing AsapRealizer:
H. van Welbergen, R. Yaghoubzadeh and S. Kopp. _AsapRealizer 2.0: The Next Steps in Fluent Behavior Realization for ECAs_ in: Intelligent Virtual Agents, 14th International Conference, LNCS, volume 8637, Springer, pp 449–462, 2014 [[paper](http://www.herwinvanwelbergen.nl/publications/asaprealizer2.pdf|download)]\\
\\


## Getting Started
 * [[Download]] -- _Obtain the latest releases right now_
 * QuickStart -- _The fastest way to get a talking avatar on your screen_
 * AsapRealizerDemo from source -- _Compiling and running the bleeding edge version of the AsapRealizerDemo_
 * UsingAsapRealizerWithIpaaca -- _Connecting AsapRealizer to the [[Ipaaca]] middleware system_
 * MakeYourOwnProject -- _Various ways to start integrating AsapRealizer with your own work_

 * [[Licenses]] -- _Explanation of the GPL3 license used for AsapRealizer, and the plans to move to more flexible licenses_

== Using AsapRealizer
 * [[SendingBML]]
 * InterpretingFeedback
 * [[Debugging]]

## Behavior Markup Language
 * [[BML]] -- _Information about the BML standard in AsapRealizer_
 * [[BMLA]] -- _Documentation on AsapRealizer's BML extensions that provide top-down plan adaptability and incrementality_
 * [[BMLT]] -- _Documentation for the custom behavior types defined in BML-Twente_
 * [[MURML]] -- _AsapRealizer's MURML BML extension_
 * [[BMLIPAACA]] -- _Sending ipaaca messages with AsapRealizer_
 * [[BMLP]] -- _Documentation for the custom behavior types of the PictureEngine_
 * [[BMLIS]] -- _Coming soon_
 * [[LiveMocap]] -- _Extensions to embed live motion capture performance of specific bodyparts in the realization_

== Behavior Modalities
 * [[Speech]]
 * [[Gesture]]
 * FacialAnimation

== [[Environments|Environments and Embodiments]]
 * FaceEmbodiment
 * RenderBodyEmbodiment
 * PhysicalEmbodiment
 * [[JComponentEnvironment|JComponentEnvironment and UI Construction using the VirtualHumanSpec]]
 * [[BodyAndFaceEmbodiment|BodyAndFaceEmbodiment and redirecting joint rotations and facial animation from the FaceEngine/AnimationEngine]]
 * [[TTSGenerator]]

## Virtual characters
 * [[Armandia]]
 * [[Billie]]
 * [[Vince]]
 * [[NewCharactersUsingAutodeskCharacterGenerator]]
## Configuration of AsapRealizer's default Engines
 * [[Bindings]]
 * SpeechEngine
 * FaceEngine
 * PictureEngine
 * TextEngine
 * AnimationEngine
 * EmitterEngine (e.g. for breathing, blinking)

## Tools
 * [[MURMLKeyframeEditor]] -- _Creates and edits keyframe animations in the MURML format_

## Develop
 * GitRepositories -- _List of git and svn repositories used within AsapRealizer and how to get access to them_
 * ContinuousIntegration
 * BuildSystem -- _Detailed documentation of the build system included in the release_
 * UsingAsapRealizerInEclipse

 * VirtualHumanLoader -- _Specifying, configuring, and loading a Virtual Human and its behavior repertoire_
 * RealizerPort -- _Connecting AsapRealizer to your application: sending BML to the Virtual Human and receiving feedback about its performance_
   * MiddleWareConnection -- _Hooking up AsapRealizer to your own middleware framework_
 * [[| Javadoc for AsapRealizer](https://ci.clf.cit-ec.de/view/SOA/job/Asap-trunk-daily-CIT/javadoc/?)] 
 * UsingResources -- _How to refer resources such as avatars and gesture repertoires on the classpath and in your code_
 * AssetCreation -- _Add new gesture repertoire, new avatar bodies and faces, etc._

## Extend AsapRealizer
 * ModalityEngines -- _How to add engines for new modalities, such as a robot body or a speech engine_ 
 * ProgrammingGuidelines -- _Testing, logging, and other things in AsapRealizer_

## Support
 * [[FAQ]]/Troubleshooting -- _Frequently Asked Questions and Frequently Occuring Problems_
 * [[Forum]] -- _Ask questions and help each other in the forums_
 * ImproveDocumentation -- _Your support in improving the documentation is highly appreciated_
 * ReportBugs -- _report bugs and request features using tickets_
 * [[Contact]] -- _Contact the main developers_
 
## Acknowledgements
 * PublicationsAboutAsapRealizer -- _Covering various aspects of the system_
 * UserGallery
 * ContributorsAndAcknowledgements -- _A list of the many many people who contributed over the years_