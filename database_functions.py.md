The database_functions.py contains all functions for which affect the [db.json](https://github.com/FabSchilling/WarframePrimeManager/wiki/JSON-files#dbjson) file.

# Functions
## def updateDatabase()
Retrieves the [allinone.json](https://github.com/FabSchilling/WarframePrimeManager/wiki/JSON-files#allinonejson) and startes the reset mechanism for the [db.json](https://github.com/FabSchilling/WarframePrimeManager/wiki/JSON-files#dbjson).

## def resetDatabase()
Purges the db.json and generates a new db.json from the allinone.json.

## def loadDataFromJSON(path):
Loads a json file from path <path> and returns the data.

## def saveRelicDataToDatabase(data)
Uses the data <data> to fill the db.json.

## def getListOfPartsFromItem(item)
Returns a list of parts for an item <item><br>
e.g. `getListOfPartsFromItem("Kronen")` --> `['Kronen Prime Blade, 'Kronen Prime Handle', 'Kronen Prime Blueprint'`

## def getVaultedRelicsFromData(data)
Extrects the curently vaulted relics from the data.

## def getAllRelics()
Returns all relics.

## def isRelicVaulted(tier, type)
Returns True if the relic is vaulted and false if otherwise.


