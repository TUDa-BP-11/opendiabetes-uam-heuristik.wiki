The OpenDiabetes-NSApi module contains a [NightscoutImporter](#NightscoutImporter) and a [Profile Parser](#Profile-parser). All measurments and treatments are converted into VaultEntrys for easier and consistent handling while implementing e.g. algorithms.

# NightscoutImporter
The NightscoutImporter parses a Nightscout JSON array containing **Entries** and/or **Treatments**, on to a List of VaultEntries. 
Currently the following VaultEntryTypes are supported: 
* `GLUCOSE_CGM` for blood glucose entries
* `MEAL_MANUAL` for meals
* `BOLUS_NORMAL` for bolus treatments
* `BASAL_MANUAL` for basal treatments

Each object in the array is checked for possible VaultEntries as specified below.
Note, that a seperate VaultEntry will be created everytime a condition is met. This means that the returned List of VaultEntries might have more entries than the initial array.

if Object contains key | value of key | resulting VaultEntry
-|-|-
 `"type"` | `"sgv"` |VaultEntryType `GLUCOSE_CGM`, Date `date`, double` sgv`
 `"carbs"` |  not `null` |VaultEntryType `MEAL_MANUAL`, Date `date`, double `carbs`
 `"insulin"` | not `null` |VaultEntryType `BOLUS_NORMAL`, Date `date`, double `insulin`
`"eventType"`| `"Temp Basal"`|VaultEntryType `BASAL_MANUAL`, Date `date`, double `rate`, double `duration`


# Profile Parser

The profile parser accepts a JSON Object as a String and returns a Profile with 

entry | explanation
-|-
ZoneId `timezone` | 
double `sensitivity` | insulin sensitivity
double `carbratio` | insulin-to-carb ratio
List &lt;BasalProfile &gt; `basalProfiles` | standard basal stettings

