# How to Create New Posters
Hi, in this tutorial you will learn how to make a poster (similar to maps on java) with a few simple steps

* First of all open your branch in vscode and make sure you have **nodejs** installed.
* open the directory with the terminal Trebesin-MC/etc
* type node .\generateBlock.js
* type the id of the block:
  1. the id is case sensitive. To avoid confusion make it all lovercase
  2. if you are generating multiple for a connected image add _[locationLetter][locationNumber]
    * for instance for left upper poster it would be [blockID]_a1
  3. this needs to be disticnt. Don't choose generic ids like "poster_a1" or "map"
  4. A Nice example is: logo_trebesin_mc or pricetable_bufet_a1
* for the namespace type "trebesin"
* copy the filepath to the resource pack example: ..\development_resource_packs\Trebesin mod [RP]
* copy the filepath to the behavior pack example: ..\development_behavior_packs\Trebesin Mod [BP]
* Add the language data:
  1. type "en_US=[display name for the poster]" good display name has to include the [locationletter] and [locationNumber] (unless it's a single poster)
  2. type "en_GB=[display name for the poster]" - give the same display name as the previous
  3. type "cs_CZ=[czech display name for the poster]" - give the same display name in czech

  4. example:
    * en_US=pricetable bufet A1
    * en_GB=pricetable bufet A1
    * cs_CZ=cenovka bufet A1
* type "done"
* the last thing you have to do is put the texture file (has to be 128x128 pixels, .png file) with the name: [blockId].png in directory: Trebesin-MC\development_resource_packs\Trebesin mod [RP]\textures\. keep in note that this has to be done for each poster
* increment 1 in the last digit of version in header: Trebesin-MC\development_resource_packs\Trebesin mod [RP]\manifest.json OR clear your server cache in <minecraft settings>->storage->cached data->Trebesin
* create a pull request to the "beta" or "stable" branch (stable will be faster).

**The poster will be in creative menu with the display name once the pull request is accepted!**