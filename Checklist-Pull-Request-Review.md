This is a checklist for all pull request reviews into the master branch.

    WIP!

## General
* Travis CI Build successfull
* Coverity Scan executed
* Scope is appropriate
  * if more than one feature is merged by this pull request, they have to be logically connected
* Module is appropriate
  * the changes are applied in the lowest possible place on the hierarchy list of modules
* Access is appropriate
  * all fields, methods and classes have the most restrictive access possible (private < protected < package < public)
* Documentation is complete
  * all methods that are not private have appropriate JavaDoc
    * private methods should be documented if the method name does not immediately explain the methods purpose
  * getters and setters are excluded if the only thing they do is getting or setting an objects field
* Modularity is kept
  * no cyclic references between modules are introduced
  * design patterns are applied (see below)
    * main module: Strategy Pattern for algorithms and dataproviders
    * nsapi module: Template Method Pattern for parsers
* Style and Layout
  * package and class names make sense, method names are self explanatory but short
  * easy to read and understand

## Tests
* All implemented tests are executed by travis
  * a test that is known to be broken can be excluded from execution only, if another test tests the same feature
    * broken tests should be documented for why they are still needed (fix may be coming later, or they are kept for reference)
* All public methods are tested
  * all methods, that are not getters and setters, have to be tested
    * exceptions to this rule have to be explained in detail
* Methods which have no restrictions on their arguments are tested with all possible arguments
  * if an exhaustive test of all arguments is not possible, the arguments are randomized over the entire range of possible arguments
* Methods which have restrictions on their arguments are tested for appropriate error messages or exceptions if they are executed with invalid arguments

## Design Patterns
### Strategy Pattern
* The two strategy interfaces are:
  * `Algorithm`
  * `Dataprovider`
* The strategy implementations exclusively use their interface methods for communication with other classes
* The main program does not execute methods on conrete implementations of the strategy but only methods of the strategy interfaces (with the exception of the constructors)

### Template Method Pattern
* The template interfaces are:
  * `Parser<T>`
    * method: `T parse(String)`