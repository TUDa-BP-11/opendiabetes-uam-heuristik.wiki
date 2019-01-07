Welcome to the opendiabetes-uam-heuristik wiki!

The opendiabetes-uam-heuristik project consists out of several modules. All modules contain a `src` directory with the sourcecode and a `test` directory with test classes.

The global build.xml ant file contains targets for all modules which will automatically build all internal dependencies in the correct order.

Additionally, each module has its own build script which contain multiple targets but generally should contain at least the following (WIP!):
* `main` - default target, compiles the sourcecode and creates a jar containing the compiled classes and all needed libraries in the `out` directory.
* `full` - unjars the libraries, compiles the sourcecode, runs all tests and creates a jar containing the compiled classes and all needed libraries in the `out` directory.
* `test` - compiles and runs the tests
* `unjar` - unjars all libraries into the `bin` directory

The modules will be explained in detail on the following pages:
* [Nightscout API](https://github.com/TUDa-BP-11/opendiabetes-uam-heuristik/wiki/NS-Api)
* [Synchronizer](https://github.com/TUDa-BP-11/opendiabetes-uam-heuristik/wiki/Synchronizer)

## Ant
Ant version 1.10.3 or newer is needed to execute the tests included in this project. If you just want to compile the project, Ant 1.9.x is sufficient.
Ant can be downloaded [here](https://ant.apache.org/bindownload.cgi).

### Netbeans
To update Ant for Netbeans, first exit Netbeans and locate its installation directory. We will call this directory `{INSTALL_DIR}`. Open `{INSTALL_DIR}/extide/ant` and replace the `lib`, `bin` and `etc` directories with the new versions that you just downloaded. Make a backup beforehand, if you want to switch back at a later point. Start Netbeans.

Next to add JUnit to Ants classpath go to `Tools` -> `Options` -> `Java` and in the `Ant` tab in the `Classpath` section press `Add JAR/ZIP`. Navigate to where you have cloned this project to and select all files in the `lib/junit` directory. Press Apply and Ok. Netbeans is now able to run all tests included in this project.

### IntelliJ IDEA
To update Ant for IntelliJ IDEA, first exit IntelliJ and locate its installation directory. We will call this directory `{INSTALL_DIR}`. Open `{INSTALL_DIR}/lib/ant` and replace the `lib` directory with the new versions that you just downloaded. Make a backup beforehand, if you want to switch back at a later point. Start IntelliJ.

Next to add JUnit to Ants classpath, open the `Ant Build` toolbar. If no builds are shown here, you have to add them first by right clicking the appropriate build.xml file and using `Add as Ant Build File`. In the Ant Build toolbar right click on the build you want to modify and select `Properties`. In the `Additional Classpath` tab press `Add`. Navigate to where you have cloned this project to and select all files in the `lib/junit` directory. Press Ok. IntelliJ is now able to run all tests included in this project.
