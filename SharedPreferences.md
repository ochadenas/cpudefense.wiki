The application uses the following keys in SharedPreferences:

* STATUS: 
1. "running" when in an active game, playing a level; 
1. "completed", when the most recent level has been completed.
* MAXSTAGE: number of the highest level that has been completed
* LASTSTAGE: number of the level that was last played (but not necessarily finished). May be less or greater than MAXSTAGE.
* global: JSON-encoded string. Data that is not level-related. Such as global setting, but also the number of available coins.
* levels: JSON-encoded string. Data on each of the levels, such as coins gathered and available.
* upgrades: JSON-encoded string. Data on the heroes, i.e. which heroes are hired and to which upgrade
* thumbnail_xx, where xx is the level number: Encoded bitmap of a screenshot of the respective level
* state: JSON-encoded data on the current level. Used to restore the current game.

