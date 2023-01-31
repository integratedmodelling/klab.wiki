This wiki page contains information needed to set up the recommended IDE for the k.LAB project.

# Requirements
- [OpenJDK](https://openjdk.org/projects/jdk/) 11 or more.

# Installation steps

## Download Eclipse IDE
Download [Eclipse IDE for Java and DSL Developers, version 2022-03](https://www.eclipse.org/downloads/packages/release/2022-03/r/eclipse-ide-java-and-dsl-developers) and install it.

This tutorial will assume that the user has downloaded the recommended version.
Errors caused by alternative IDEs or versions are not covered in this tutorial.

## Install the plugins
Download the following plugins from the Eclipse marketplace:
- Groovy Development Tools
- Eclipse Nebula Incubation Widgets
- Eclipse Nebula Stable Widgets

# Configuration
## Modify the API baseline error
After importing the project, the IDE might complain about an error regarding the API baseline.

Despite being marked as an error, this issue does not affect the project. Therefore, the severity can be safely lowered to a warning.
Right click on the error and select "Quick fix".

![Error API baseline](https://user-images.githubusercontent.com/88722294/215715274-8ba43307-5586-4653-be20-22de5df0d311.png)

On the next window, select "Configure API problem severity" and "Finish".

![Quick fix](https://user-images.githubusercontent.com/88722294/215715326-e94f8f86-d51b-4d44-a661-ab89ae04c9e5.png)

At the new window, modify the "Missing API baseline" level to "Warning". Apply changes and recompile.

![API baseline](https://user-images.githubusercontent.com/88722294/215731432-5a3338f9-a40e-40bf-b577-f729a5ac976e.png)

## Set the compilation target to Java 11
The project is ready to work with Java 11. The compiler compliance level con be seen at the "Preferences" menu. Go to "Java"->"Compiler" to see the options for the compiler version.

![Java 11](https://user-images.githubusercontent.com/88722294/215740934-3fd985f8-3ede-4999-aeb0-bc74dcbb2c44.png)
