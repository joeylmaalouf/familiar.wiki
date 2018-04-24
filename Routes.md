| Route | Request Type | Request Data | Response Data | Notes |
|:--|:--|:--|:--|:--|
| `/spells` | GET | required: none<br>optional: `casttime`, `components`, `duration`, `level`, `link`, `longdesc`, `name`, `restriction`, `range`, `save`, `school`, `shortdesc`, `spellres`, `target`  | list of spells that meet criteria | spells returned will be filtered based on any passed optional parameters |
| `/spells` | POST | list of spells to add | success status, error message | admin-only; adds spells from list to database, overwrites duplicates based on spell name |
| `/spells/custom/add` | POST | user, list of spells to add | success status, error message | adds a user's custom spells to their account |
| `/spells/custom/get` | POST | user | success status, error message, spells | returns a user's custom spells |
| `/spells/lists` | GET | none | list of spell list names | spell lists are named for the class[es] that learn/cast from them |
| `/spellbooks` | GET | user | list of user's spellbooks | |
| `/spellbooks` | POST | user | name of created spellbook | |
| `/spellbooks` | DELETE | user | unique id of deleted spellbook | |
| `/spellbooks/:uid` | GET | user | list of spells in specified spellbook | |
