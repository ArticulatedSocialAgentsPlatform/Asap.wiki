Asap is jointly developed on Ubuntu and Mac. We recommend using these operating systems. Most Asap components are OS-neutral and also function on other Linux distributions and on Windows.

### Ubuntu Setup
- Install Java 8

    `sudo apt-get install openjdk-8-jdk`

  - if openjdk is not available on your machine:
    - Download the JDK from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
    - Install it as mentioned [here](https://wiki.ubuntuusers.de/Java/Installation/Oracle_Java/Java_8/)

- Install ant > 1.8

    `sudo apt-get install ant`

### Mac Setup

### Windows Setup
- Install Java 8 ([Download](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html))
- Install Python 2.7.x ([Download](https://www.python.org/))
  - Check path variables
    1. `Control Panel -> System -> Advanced system settings -> (Advanced) -> Environment Variables`
    2. Check `System variables -> Path` for Python27
    3. Add path to Python folder to the Path variable
        
        `...;C:\Python27` (_default python path_)
    
    4. Click `OK`. No restart is required.
- Install apache ant ([Download](http://ant.apache.org/)) > 1.8.2
  - Add the ant bin directory to your Path variable