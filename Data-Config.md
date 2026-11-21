While the mod config controls a lot of the functionality of the mod, the data config is the foundational data that makes the mod work. It is primarily developer-oriented and is not designed with user friendliness in mind.

> Note: The data config has less checks and balances in the code to make sure that values are correct. Any errors caused from editing the data config will not receive support.

# Faction Config
The most important part of the data config is the faction config. This controls all of the various factions in the mod and how they function in simulated battles and in game.

| Variable  | Description | Value |
| --------- | ----------- | ----- |
| color  | The factions color on the map | Hex Color Code |
| base  | The map name of the faction's base | String (Optional) |
| botNames | A list of regular bots that are spawned as usual | String List |
| extraBotNames | A list of bots that belong to the faction BUT won't be spawned by the mod | String List |
| mobileBosses | A list of bosses that will be spawned at different locations | String List |
| staticBosses | A list of bosses that belong to the faction BUT won't be spawned by the mod | String List |
| strength | The default strength for the faction's locations | Float (0.0 - 1.0) |
| defensiveness | Damage reduction for a faction in simulated battles | Float (0.0 - 1.0) |
| aggressiveness | How much a faction tries to spread out | Float (0.0 - 1.0) |
| distanceReduction | Strength penalty for spreading | Float (0.0 - 1.0) |
| maxStrengthBuild | Maximum strength a faction can reach passively | Float (0.0 - 1.0) |
| persistent | If true, the faction won't be removed as a contestant if it loses control over all nearby locations | Bool |
| uprising | Percent chance a faction will appear as a contestant to any location | Float (0-100) |
| phantom | If true, the faction will vanish after taking control over a location | Bool |
| defaultRepUsec | Obsolete, exists only for temporary reputation with a faction. | Float |
| defaultRepBear | Obsolete, exists only for temporary reputation with a faction. | Float |
| defaultRepScav | Obsolete, exists only for temporary reputation with a faction. | Float |
| gainRep | If true, a player can gain or lose reputation with this faction. | Bool |
| associatedTrader | If set and the player enabled trader reputation, the provided trader's reputation will be set to the faction's. | MongoID |
| modSupport | The mod GUID and the faction that replaces this one if the mod isn't present. | String and String |
| factionAttitude | The table of attitudes against other factions, -1 (Hostile), 0 (Neutral), 1 (Friendly). | Dictionary String to Int |


***
# Default Territories
A table of location names (internal not official) that determines the starting location of all factions and other info.

| Variable  | Description | Value |
| --------- | ----------- | ----- |
| holder | The faction that holds the location at the start | String |
| locked | If the location will not be simulated at the start | Bool |
| modLockGuid | A GUID for a mod that when present, the location will be unlocked | String (Null to deactivate) |


***
# Location Names
A list of location names that will be simulated and recognized by the mod.


***
# Duplicate Locations
A table of duplicate map names to their corresponding map name that will have the listed duplicate locations use and alter the data of the original map.


***
# Reputation Presets
A list of presets (faction selection) for the player to select at the start of the mod which will give the listed reputation for each faction for BEAR, USEC, and SCAV profiles.


***
# Saved Quest Rewards
The numeric enum ids for faction rewards that result in the mod saving them which blocks the reward of that type from being redeemed twice.