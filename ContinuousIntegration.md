## Continuous Integration
Various Asap projects, including AsapRealizer and [[Ipaaca]] are continuously built and tested by [[http://jenkins-ci.org/|Jenkins]] integration servers at Hmi and CITEC.

### CI @ CITEC
CITEC's CI server can be accessed at https://ci.clf.cit-ec.de/ within Bielefeld University. Use the HRZ vpn client to access it at home:
http://www.uni-bielefeld.de/hrz/neu/unser_angebot/netzzugang/#T-2. The CI server delegates the integration process to the Itchy build slave (located under Herwin van Welbergen's desk). 
It tests AsapRealizer's and Ipaaca's deployment under Ubuntu 12.04 LTS (64 bit). The CITEC build server is managed by the people of the continuous integration project: https://projects.cit-ec.uni-bielefeld.de/projects/ci. 
Itchy is managed by Herwin van Welbergen. Daily builds can be found under http://itchy.techfak.uni-bielefeld.de/ivyrepos/.

### CI @ Hmi
HMI does no longer manage a CI server.
