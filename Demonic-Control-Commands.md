Demonic Control meta control script for Asheron's Call.


# List of Commands
* `#check` This will check the timers on the highest rewarding quests and give you their availablity.
* `#gamble` runs your character to the level 750 island and tries to gamble inside the hut.
* `#raretracker` This is a temporary command while I test the viability of a function that automatically activates rares every 3 minutes before they expire.
* `#drop ItemName` This will force all of your characters to drop a specific item named `ItemName`. You can also use `#dd` with a single character that has the item selected. This will spout out the command for the others to drop the item without having to spell it out.
* `#medkits` will take you to Asheron's Castle and buy you 3 Light Infused Medical Kits, if you do not have the best medkit and do not have 3 medkits already.
* `#unlock` this will automatically debuff the closest door and try to pick it.

## Configuration Settings
* `#demonset config` - this is the basic command to show you the configuration settings you have already set or are at default. The output of the command shows you the keyword and the setting. Such as `lootprofile = Demonic11` means that if you use `#demonset lootprofile NewProfile` it will change your loot profile to `NewProfile.utl`
* `#demonset watchlist` - this lists the current watchlist
* `#demonset watchlist clear` this will remove all names from the watchlist
* `#demonset watchlist Name` this adds the Name to the watchlist.
* `#demonset watchlist target` this will add whoever you have targeted into the watchlist.

## Modes
Modes are really just easy ways to change profiles for all of your characters at the same time. The format of profiles is <charactername>-<modename>. The character name must be exact, capitalization is important. If you want the meta to create the profiles for you, go into a mode and allow it a few minutes to create the default filled profile. Then you can go in and edit it.
* `#mode reset` this deletes variables pertaining to modes and resets your character to a profile named <charactername>, which is the default.
* `#mode dino` puts your characters in dino mode, which enables recalling on death by any member of your team.
* `#mode dragon` puts your team into dragon mode, but it meant to be used after dino mode, so it doesn't have a specific profile.

## Sorting
* `#sort <1-9>` this will sort whichever pack you say by number. The packs are numbered top to bottom, from 1 to 9.
* `#bite <1-9` this will sort that particular pack, by number, of its critical strike chance (property 147).


## Muling