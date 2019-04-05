Welcome to the opendiabetes-uam-heuristik wiki!

This project addresses the problem of un-announced-meals (UAM) during type 1 diabetes mellitus treatment, especially in artificial pancreas (AP) systems. Artificial pancreas systems regulate blood glucose via an insulin pump. Current AP developments are mostly open-loop-systems that include the announcement of meals. The first step to closing the loop entirely requires removing meal announcement.
Our goal is to calculate meals precisely with few measured values based on given blood glucose values and insulin treatments.

# Table of contents
* [Modules](#modules)
* [Getting Started](#getting-started)
* [Compilation and Deployment](#compilation-and-deployment)
  * [Building with Ant](#ant)
  * [Tests](#tests-and-your-nightscout-instance)
* [Useful links](#Links)

# Modules
This project consists out of multiple modules. The core module is the Nightscout API implementation which is used to send and receive data from a Nightscout server. The Synchronizer module is used to synchronize two Nightscout instances for testing. The Algorithm module is used to calculate unannounced meals.

The modules will be explained in detail on the following pages:
* [Nightscout API](Nightscout-API)
* [Synchronizer](Synchronizer)
* [Main/Algorithm](Algorithm)

# Getting Started

## Compilation and Deployment
### Ant
Ant version 1.10.3 or newer is needed to execute the tests included in this project. If you just want to compile the project, Ant 1.9.x is sufficient.

Ant can be downloaded [here](https://ant.apache.org/bindownload.cgi).

#### Netbeans
To set the correct Ant version in Netbeans, go to `Tools` -> `Options`, open the `Java` tab and select the `Ant` tab. Check that you are using the correct version of Ant. If not you can change it here. Next, in the `Classpath` section, press `Add JAR/ZIP`. Navigate to where you have cloned this project to and select all files in the `lib/junit` directory. Press `Apply` and `Ok`. Netbeans is now able to run all tests included in this project.

#### IntelliJ IDEA
To set the correct Ant version in IntelliJ, open the `Ant Build` toolbar. If no builds are shown here, you have to add them first by right clicking the appropriate build.xml file and using `Add as Ant Build File`. In the Ant Build toolbar right click on the build you want to modify and select `Properties`. In the `Execution` tab check that you are using the correct version of Ant. If not you can change it here. Next, in the `Additional Classpath` tab, press `Add`. Navigate to where you have cloned this project to and select all files in the `lib/junit` directory. Press `Ok`. IntelliJ is now able to run all tests included in this project.

### Tests and your Nightscout instance
Most tests need a working Nightscout instance to run successfully. If you want to run tests locally you can simply set the following environment variables:
* `NS_HOST`: Your NS instance (scheme: `http(s)://your-host.com:1234`)
* `NS_APISECRET`: API-Secret of your NS instance

Travis uses [encrypted environment variables](https://docs.travis-ci.com/user/environment-variables/#defining-encrypted-variables-in-travisyml) to set these variables before executing ant. The variables are defined in the `.travis.yml` file.

### Links

* [Calculating unannounced meals](Algorithm#How-our-algorithms-work)
* [Setting up a local Nightscout server](Setting-up-a-local-Nightscout-Server)
* [Synchronizing two Nightscout instances](Synchronizer#examples)
* [Using the Nightscout API in your Java project](Nightscout-API#library-usage)
* [Implementing a new algorithm](Implementing-a-new-algorithm)
* [Implementing a new data provider](Implementing-a-new-data-provider)
* [Mapping Nightscout data on to VaultEntry data](Mapping-Nightscout-data-on-to-VaultEntry-data)