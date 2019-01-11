Welcome to the opendiabetes-uam-heuristik wiki!

The opendiabetes-uam-heuristik project consists out of several modules. All modules contain a `src` directory with the sourcecode and a `test` directory with test classes.

The global build.xml ant file contains targets for all modules which will automatically build all internal dependencies in the correct order.

Additionally, each module has its own build script which contain multiple targets but generally should contain at least the following (WIP!):
* `clean` - cleans the output and build directories.
* `init` - initializes the output and build directories.
* `main` - **default target**, compiles the sourcecode and creates a jar containing the compiled classes and all needed libraries.
* `full` - cleans everything, unjars the libraries, compiles the sourcecode, runs all tests and creates a jar containing the compiled classes and all needed libraries.
* `test` - compiles and runs the tests.
* `unjar` - unjars all libraries.
* `compress` - compresses the compiled classes into a jar archive.

The modules will be explained in detail on the following pages:
* [Nightscout API](https://github.com/TUDa-BP-11/opendiabetes-uam-heuristik/wiki/NS-Api)
* [Synchronizer](https://github.com/TUDa-BP-11/opendiabetes-uam-heuristik/wiki/Synchronizer)

## Ant
Ant version 1.10.3 or newer is needed to execute the tests included in this project. If you just want to compile the project, Ant 1.9.x is sufficient.

Ant can be downloaded [here](https://ant.apache.org/bindownload.cgi).

### Netbeans
To set the correct Ant version in Netbeans, go to `Tools` -> `Options`, open the `Java` tab and select the `Ant` tab. Check that you are using the correct version of Ant. If not you can change it here. Next, in the `Classpath` section, press `Add JAR/ZIP`. Navigate to where you have cloned this project to and select the following files in the `lib/junit` directory:
* `junit-platform-commons-1.x.x.jar`
* `junit-platform-engine-1.x.x.jar`
* `junit-platform-launcher-1.x.x.jar`

Press Apply and Ok. Netbeans is now able to run all tests included in this project.

### IntelliJ IDEA
To set the correct Ant version in IntelliJ, open the `Ant Build` toolbar. If no builds are shown here, you have to add them first by right clicking the appropriate build.xml file and using `Add as Ant Build File`. In the Ant Build toolbar right click on the build you want to modify and select `Properties`. In the `Execution` tab check that you are using the correct version of Ant. If not you can change it here. Next, in the `Additional Classpath` tab, press `Add`. Navigate to where you have cloned this project to and select the following files in the `lib/junit` directory:
* `junit-platform-commons-1.x.x.jar`
* `junit-platform-engine-1.x.x.jar`
* `junit-platform-launcher-1.x.x.jar`

Press Ok. IntelliJ is now able to run all tests included in this project.

## Tests and your Nightscout instance - environment variables
Most tests need a working Nightscout instance to run successfully. If you want to run tests locally you can simply set the following environment variables:
* `NS_HOST`: Your NS instance (scheme: `http(s)://your-host.com:1234`)
* `NS_APISECRET`: API-Secret of your NS instance

Travis uses [encrypted environment variables](https://docs.travis-ci.com/user/environment-variables/#defining-encrypted-variables-in-travisyml) to set these variables before executing ant. The variables are defined in the `.travis.yml` file.