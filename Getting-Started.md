## General Notes

> 📦 codi-native is developed in Scala and used as a direct JAR dependecy by other projects. The future roadmap is to make codi-native available as an SBT maven package. The compiled JAR is not explicetly tested with any Java environment, but usage may be possible.

> 🚀 A further goal is to release codi-native in parallel as a direct port in other languages such as Java, Python and C#. If you are interested in creating such a port, feel free to contact the modicio team by creating an issue and we are going to provide support and repository access.


## Using codi-native in your Project

As of right now, codi-native can only be build from sources. 

**Directly use the compiled dist package** by going to the CI log of the repository [here](https://github.com/modicio/codi-native/actions). On this page, click on the top-most successful CI run. The ``dist`` package is provided as an artifact that can be downloaded as ZIP. The unpacked archive contains the current codi-native build as a JAR that can be used directly. Alternatively, the compiled .class files are available as well.

**Compile codi-native yourself** by cloning this repository. You need SBT (Scala build system) and a recent JDK (we recommend OpenJDK 14+) installed and working on your system. In the toplevel directory where the build.sbt and README is located, execute ``sbt package``. Afterwards the build artifacts and the compiled JAR is located in the generated ``target/`` folder.

## Basic Setup

Some examples for initial model definitions are provided in our [example collection](https://github.com/modicio/codi-native/wiki/Example-Models)

## Usecases by Example