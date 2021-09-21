
[[BibAdd(wiki:BibTexElckerlycPublications)]]
# RealizerPort
## what is a realizerport
See [[BibCite(reidsma2011intetainelckerlyc)]] 

## How to send BML to the agent
A good example of how to use AsapRealizer in an application, that is: load a virtual human, and send BML to it can be found in the demo `AsapDemo/AsapRealizerDemo/src/asap/realizerdemo/AsapRealizerDemo.java`.

TODO: rewrite for AsapRealizer; this is now just an option in the XML, right?
You can also start a TCPIP server for your virtual human. The Realizer will then listen on a certain port for messages containing BML, and will send the feedback back over another channel. The VirtualHumanSpec documentation explains how to specify the server. The demo `HmiDemo/EnvironmentDemos/src/hmi/examples/TCPIPAdapterDemo.java` shows one way to connect to the Elckerlyc Realizer via a TCPIP connection. This allows you to run the virtual human on a separate machine.



### BiBTeX
Bibtex references stored on: BibTexElckerlycPublications
[[BibRef]]

## User contributions
This page is not yet complete. Ask specific questions below.
[[ViewTopic()]]