# Table of contents
* [General](#general)
* [Methods](#methods)
* [Example](#example)

# General
The OpenDiabetes-DataProvider module provides an interface `AlgorithmDataProvider`. If you want to implement a new data provider you can simply do that by creating a new class for your data provider that implements the interface. Every data provider should at least implement the following methods: `getGlucoseMeasurements()`, `getBolusTreatments()`, `getBasalTreatments()`, `getProfile()`.

The interface `AlgorithmDataProvider` provides a default method `close()`. You can implement this method if you have open resources to close.

The methods are explaned in detail down below.

After implementing your data provider you have to instantiate it in the `de.opendiabetes.main.Main` class.

# Methods
| type | name | return | description |
|-|-|-|-|
| `List<VaultEntry>` | `getGlucoseMeasurements()` | returns a list of VaultEntries with type `de.opendiabetes.vault.container.VaultEntryType#GLUCOSE_CGM` | get a list of insulin bolus treatments for calculation |
| `List<VaultEntry>` | `getBolusTreatments()` | returns a list of VaultEntries with type `de.opendiabetes.vault.container.VaultEntryType#BOLUS_NORMAL` | get a list of insulin bolus treatments for calculation |
| `List<VaultEntry>` | `getBasalTreatments()` | returns a list of VaultEntries with type `de.opendiabetes.vault.container.VaultEntryType#BASAL_PROFILE` | get a list of insulin basal treatments for calculation |
| `Profile` | `getProfile()` | returns the Nightscout profile | get the Nightscout profile to use |

#### default method
| name | description |
|-|-|
| `default void close()` | gets called before exiting the program, closes open resources |

# Example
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
