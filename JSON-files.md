# JSON files
## allinone.json
The allinone.json is created and mantained by Devove & VoiD_Glitch and You can get it [here](http://destiny.trade/). It containes all the necessary data for this project mainly the relic infromation.

## db.json
db.json is a database file from TinyDB and is generated out of the allinone.json. It containes all the necessary relic data.<br>
The structure of one entry is: <br>
`{"name": <name>, "type": <type>, "tier": <tier>, "rarity": <rarity>, "vaulted": <true/false>}` <br>
e.g. `{"name": "Kronen Prime Blade", "type": "K2", "tier": "Axi", "rarity": "Rare", "vaulted": True}`

## db_relic.json
db_relic.json is a database file from TinyDB and is used to store which relics the user has.<br>
The structure of one entry is: <br>
`{"type": <type>, "tier": <tier>}` <br>
e.g. `{"type": "K2", "tier": "Axi"}`

## db_wanted.json
db_wanted.json is a database file from TinyDB and is used to store which parts the user wants to acquire.<br>
The structure of one entry is: <br>
`{"item": <item>, "name": <name>}` <br>
e.g. `{"item": "Kronen", "name": "Kronen Prime Blade"}`