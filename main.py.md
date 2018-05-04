Combined with the warframeprimemanager.kv the main.py is used to make the gui. Every class is a differnt screen and the methods in the class many add,remove or change widgets (for example buttons). 

# class StartScreen(Screen)
## def addWidgetForPartsInWanted(self)
Adds the Buttons for every part in db_wanted.json.

## def addWidgetForRelicsOFPart(self, button)
Adds all the relics of a single part.

## def addWidgetForRelic(self)
Adds all relics that are in the db_relic.json and also is needed for a part in db_wanted.json.
Also a filter for the differnt tiers is added.

## def filterRelics(self, button)
Adds all relics that are in the db_relic.json and also is needed for a part in db_wanted.json, but only for one tier.
Also a filter for the differnt tiers is added.

## def removePartFromWanted(self, button)
Removes the widgets of one part and removes the part from the db_wanted.json.

# class ScreenTwo(Screen)
## def __init__(self, anme, **kwargs)
Adds toggleable buttons for each relic.