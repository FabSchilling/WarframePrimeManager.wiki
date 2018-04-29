# Functions
## getRelicForPartList(parts, tier = False)
Returns a list of relics from the [db_relic.json](https://github.com/FabSchilling/WarframePrimeManager/wiki/JSON-files#db_relicjson) for a given list of parts <parts>.<br>
If an tier is given only the relics in this tier will be returned.

## getAllRelics()
Returns a 2D list of all relic first dimension is the tier and the second the relic_type. The second dimension is ordered bye name.

## addRelicToRelicDB(tier, relic_type)
Adds relic to db_relic if it's not allready in it.

## removeRelicFromRelicDB(tier, relic_type)
Removes relic from db_relic.

## isRelicInRelicDB(tier, relic_type)
Checks if the relic is in db_relic. <br>
Returns `True` if it is and `False` if it isn't.

## getFilteredRelicList(tier = False):
Returns only the relics that the player has and from which he needs a part from. <br>
If a tier is given only that tier of relics will be returend.