# Table of contents
* [General](#general)
* [Methods](#methods)
* [Example](#example)

# General
The OpenDiabetes-DataProvider module provides an interface `AlgorithmDataProvider`. If you want to implement a new data provider you can simply do that by creating a new class for your data provider that implements the interface. Every data provider should at least implement the following methods: `getGlucoseMeasurements()`, `getBolusTreatments()`, `getBasalTreatments()`, `getProfile()`.

The interface `AlgorithmDataProvider` provides a default method `close()`. You can implement this method if you have open resources to close.

The methods are explaned in detail down below.

After implementing your data provider you have to instantiate it in the `de.opendiabetes.main.Main` class. You do so by registering your data provider in the `registerDataproviders()` method. If your data provider needs additional parameters you have to register them in the `registerArguments()` method.

# Methods
| method | return | description |
|-|-|-|
| `List<VaultEntry> getGlucoseMeasurements()` | returns a list of VaultEntries with type `VaultEntryType.GLUCOSE_CGM` | get a list of glucose measurements for calculation |
| `List<VaultEntry> getBolusTreatments()` | returns a list of VaultEntries with type `VaultEntryType.BOLUS_NORMAL` | get a list of insulin bolus treatments for calculation |
| `List<VaultEntry> getBasalTreatments()` | returns a list of VaultEntries with type `VaultEntryType.BASAL_PROFILE` | get a list of insulin basal treatments for calculation |
| `Profile getProfile()` | returns the Nightscout profile | get the Nightscout profile to use |

#### default method
| name | description |
|-|-|
| `default void close()` | Gets called before exiting the program. Implement this method if you have open resources to close. |

# Example
Create a new class:

    public class ExampleDataProvider implements AlgorithmDataProvider {

           @Override
           public List<VaultEntry> getGlucoseMeasurements() {
               // insert your code here
           }

           @Override
           public List<VaultEntry> getBolusTreatments() {
               // insert your code here
           }

           @Override
           public List<VaultEntry> getBasalTreatments() {
               // insert your code here
           }
 
           @Override
           public Profile getProfile() {
               // insert your code here
           }
    }

Instantiation in Main:

    public class Main {

           ...

           private static void registerDataproviders() {
  
                   //register your data provider here

                   dataproviders.put("exampledataprovider", ExampleDataProvider.class);

           }

           ...
    }

           
