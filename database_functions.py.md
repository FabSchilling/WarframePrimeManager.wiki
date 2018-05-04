The database_functions.py contains all functions for which affect the [db.json](https://github.com/FabSchilling/WarframePrimeManager/wiki/JSON-files#dbjson) file.

# Functions
## updateDatabase()
Retrieves the [allinone.json](https://github.com/FabSchilling/WarframePrimeManager/wiki/JSON-files#allinonejson) and startes the reset mechanism for the [db.json](https://github.com/FabSchilling/WarframePrimeManager/wiki/JSON-files#dbjson).

## resetDatabase()
Purges the db.json and generates a new db.json from the allinone.json.

## loadDataFromJSON(path):
Loads a json file from path <path> and returns the data.

## saveRelicDataToDatabase(data)
Uses the data <data> to fill the db.json.

## getListOfPartsFromItem(item)
Returns a list of parts for an item <item><br>
e.g. `getListOfPartsFromItem("Kronen")` --> `['Kronen Prime Blade, 'Kronen Prime Handle', 'Kronen Prime Blueprint'`

## getVaultedRelicsFromData(data)
Extrects the curently vaulted relics from the data.

## isRelicVaulted(tier, type)
Returns True if the relic is vaulted and false if otherwise.


