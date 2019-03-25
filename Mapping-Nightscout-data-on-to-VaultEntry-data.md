The OpenDiabetes-NSApi module contains a [NightscoutImporter](#NightscoutImporter) and a [Profile Parser](#Profile-parser). 

# NightscoutImporter
The NightscoutImporter parses a Nightscout JSON array containing **Entries** and/or **Treatments**, on to a List of VaultEntries. 
Currently the following VaultEntryTypes are supported: 
* `GLUCOSE_CGM`
* `BOLUS_NORMAL`
* `MEAL_MANUAL`
* `BASAL_MANUAL`

Each object in the array is checked for possible VaultEntries as specified below.
Note, that a seperate VaultEntry will be created everytime a condition is met. This means that the returned List of VaultEntries might have more entries than the initial array.

Object contains key | value of key | resulting VaultEntry
-|-|-
 `"type"` | `"sgv"` |VaultEntryType `GLUCOSE_CGM`, Date `date`, double` sgv`
 `"insulin"` | not `null` |VaultEntryType `BOLUS_NORMAL`, Date `date`, double `insulin`
 `"carbs"` |  not `null` |VaultEntryType `MEAL_MANUAL`, Date `date`, double `carbs`
`"eventType"`| `"Temp Basal"`|VaultEntryType `BASAL_MANUAL`, Date `date`, double `rate`, double `duration`


# Profile Parser

The profile parser accepts a JSON Object as a String and returns a Profile with 
* ZoneId `timezone`
* double `sensitivity`
* double `carbratio`
* List &lt;BasalProfile &gt; `basalProfiles`

