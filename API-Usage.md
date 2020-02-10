# How to use the [API](https://github.com/Geek202/LookAtThat/tree/master/src/main/java/me/geek/tom/lat/modapi)
The API is based around Forge capabilities which makes it easy to implement custom HUD data in your mod.
# [IProvidesLATInfo](https://github.com/Geek202/LookAtThat/blob/master/src/main/java/me/geek/tom/lat/modapi/IProvidesLATInfo.java)
This is the interface you need to implement in order to show custom data on the LookAtThat HUD.
The key function to implement is `getInfo()`, which is the function used by LookAtThat to query information about the block.
# How to implement
For now, use the [HudSignBlock](https://github.com/Geek202/LookAtThat/blob/master/src/main/java/me/geek/tom/lat/block/hudsign/HudSignBlock.java) and [HudSignTile](https://github.com/Geek202/LookAtThat/blob/master/src/main/java/me/geek/tom/lat/block/hudsign/HudSignTile.java) for reference.