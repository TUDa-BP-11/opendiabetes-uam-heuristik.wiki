Welcome to the opendiabetes-uam-heuristik wiki!

The opendiabetes-uam-heuristik project consists out of several modules. All modules contain a `src` directory with the sourcecode and a `test` directory with test classes. A `build.xml` ANT script contains multiple targets but generally should contain at least the following:
* `main` - default target, compiles the sourcecode and creates a jar containing the compiled classes and all needed libraries in the `out` directory.
* `full` - unjars the libraries, compiles the sourcecode, runs all tests and creates a jar containing the compiled classes and all needed libraries in the `out` directory.
* `test` - compiles and runs the tests
* `unjar` - unjars all libraries into the `bin` directory

The modules will be explained in detail on the following pages:
* [Synchronizer](https://github.com/TUDa-BP-11/opendiabetes-uam-heuristik/wiki/Synchronizer)
