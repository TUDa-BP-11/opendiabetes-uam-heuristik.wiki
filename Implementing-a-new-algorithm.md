# Table of contents
* [General](#general)
* [Instance variables](#instancevariables)
* [Methods](#methods)
* [Example](#example)

# General
The OpenDiabetes-Algo module provides an abstract class `Algorithm`.
If you want to implement a new algorithm to calculate meals you simply have to create a new class for your algorithm that inherits from the abstract class `Algorithm`.
Any algorithm that is not using a data provider has `absorptionTime`, `insulinDuration` and `profile` as inputs. If you want to use a data provider for your algorithm the inputs are `absorbtionTime`, `insulinDuration` and `dataProvider`. Every Algorithm returns a list of `MealTreatments`.
Make sure to overwrite the abstract method `calculateMeals()`.
After implementing your algorithm you have to instantiate it in the `de.opendiabetes.main.Main`class. You do so by registering your algorithm in the `registerAlgorithms()` method.

# Instance variables
| type | name | explanation |
|-|-|-|
| `long` | `absorptionTime` | time in minutes needed to absorb a meal completely |
| `long` | `insulinDuration` | duration of acting insulin in minutes |
| `Profile`| `profile` | profile data |
| `List<VaultEntry>` | `glucose` | list of glucose values |
| `List<VaultEntry>` | `bolusTreatments` | list of bolus treatments |
| `List<VaultEntry>` | `basalTreatments` | list of basal treatments |

# Methods
| name | input | return value | description |
|-|-|-|-|
| `Algorithm()` | `long` `absorptionTime`, `long` `insulinDuration`, `Profile` `profile` | `-` | Instance method to initialize variables |
| `Algorithm()` | `long` `absorptionTime`, `long` `insulinDuration`, `AlgorithmDataProvider` `dataProvider` | `-` | Instance method for using a data provider |
| `setAbsorptionTime()` | `long` `absorptionTime` | `void` | set the time needed to absorb a meal completely |
| `setInsulinDuration()` | `long` `insulinDuration` | `void` | set the effective time of an insulin treatment |
| `setProfile()` | `Profile` `profile` | `void` | set a profile |
| `setGlucoseMeasurements()` | `List<VaultEntry>` `entries` | `void` | set a list of glucose measurements for calculation |
| `setBolusTreatments()` | `List<VaultEntry>` `bolusTreatments` | `void` | set a list of insulin bolus treatments for calculation |
| `setBasalTreatments()` | `List<VaultEntry>` `basalTreatments` | `void` | set a list of insulin basal treatments for calculation |
| `setDataProvider()` | `AlgorithmDataProvider` `dataProvider` | `void` | set a data provider to invoke `setGlucoseMeasurements()`, `setBolusTreatments()`, `setBasalTreatments()` and `setProfile()` |
| `calculateMeals()` | `not specified` | `List<VaultEntry>` `mealTreatments` | abstract method to calculate meals |

# Example
Create new class:

    public class ExampleAlgo extends Algorithm {
        
           public ExampleAlgo(long absorptionTime, long insulinDuration, Profile profile) {
                   super(absorptionTime, insulinDuration, profile);
           }

           public ExampleAlgo(long absorptionTime, long insulinDuration, AlgorithmDataProvider dataProvider) {
                   super(absorptionTime, insulinDuration, dataProvider);
           }

           @Override
           public List<VaultEntry> calculateMeals() {

                   //your code to calculate meals
           }
    }

Instantiation in Main:

    public class Main {
           
           ...

           private static void registerAlgorithms() {
                   
                   //register your algorithm here

                   algortithms.put("examplealgo", ExampleAlgo.class);

           }

           ...
    }




    
 





