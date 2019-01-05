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
