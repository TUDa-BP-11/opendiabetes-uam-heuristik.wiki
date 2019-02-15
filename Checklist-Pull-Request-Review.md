This is a checklist for all pull request reviews.

    WIP!

## General
* Travis CI Build successfull
* Coverity Scan executed
* Scope is appropriate
  * if more than one feature is merged by this pull request, they have to be inseparable
* Module is appropriate
  * the changes are applied in the lowest possible place on the hierarchy list of modules
* Access is appropriate
  * all methods and classes have the most restrictive access possible (private < protected < package < public)
* Documentation is complete
  * all methods that are not private have appropriate JavaDoc
    * private methods should be documented if the method name does not immediately explain the methods purpose
  * getters and setters are excluded if the only thing they do is getting or setting an objects field
* Modularity is kept
  * no cyclic references between modules are introduced
  * design patterns are applied (see below)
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

## Design Patterns
### Strategy Pattern
* The Algorithms and Dataproviders exclusively use their interface methods for communication with other classes
* WIP