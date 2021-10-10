requirements
* QModManager 4 - Minimum 4.0.2.6
* SMLHelper (Modding Helper) - Minimum 2.9.2
* VersionChecker - Minimum 1.2.1 (OPTIONAL)

***

DAATQS - Disables the Auto adding of items to the Quickslots.
For example picking up a Fish will not result in adding it to the Quickslotbar.
Only you choose what Item you want in the Quickslotbar.
You can use your own custom list of Item/Techtypes that should be Auto added.

Installation:

    Install QModmanager
    Optional: Install Version Checker
    Extract this mod to the QMods Folder in the Game installfolder
    There is a predelivered List of Allowed Items. May take a look if you like it or enable/disable the list in the Mod Settings


Options:
The Mod add a Ingame Menu under Settings->Mods where you cann enable or disable the mod live if you wish.
Also there is a switch to enable or disable your Custom List live while you are ingame.
So for example it is possible to disable your list temporary while you transfer your stuff between lockers.

Adding your Own Techtype to the Mods:

    Go to the Predelivered "AllowList.json" in the Modfolder
    Open it with a text editor while the game is closed.
    Add your own Techtypes to the List (see: https://subnautica.fandom.com/wiki/Spawn_IDs)


Example
﻿{
    "TechType": ["builder","Knife"]
}

Know Bugs:

    Items get rearranged after Safegame reload. When a Quickslot is not filed.
    ->Sadly a Vanilla Bug. Currently nothing i can do.