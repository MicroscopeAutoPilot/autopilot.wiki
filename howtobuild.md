# How to build the project #


## Prerequisites:

Building AutoPilot requires Java JDK 8 installed on the machine.
Get it [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
Clone the repository on your machine with:

     git clone https://github.com/MicroscopeAutoPilot/AutoPilot.git

## Building with Gradle:

The AutoPilot project uses Gradle as the build system. Thanks to the Gradle wrapper you do not need to install Gradle yourself. In the cloned folder, run the following command:

    ./gradlew build
 
or in Windows:

    gradlew.bat build 

This will build the project. If you want to build the command line tool type:

    ./gradlew cmdlinetool 

If needed, you can generate Eclipse or Intellij Idea projects with:

    ./gradlew eclipse

    ./gradlew idea  