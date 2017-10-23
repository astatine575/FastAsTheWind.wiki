All code for the items that is created is in the Assets/Combat/Model/itemDataBase.cs.
# Weapons
Each weapons will have its own name, id, damage, ammo, and description. By using LitJson, it is easier to setup the description for the weapons. If player upgrade a specific weapon in the shop, then the itemList will remove the old item and get the information of the newly upgraded weapon. After that, the inventory class will add the newly upgraded item and initialize again in the controlScript in the Combat UI.
# Description for the weapons
Each weapons will have its own ID, name of the weapon, Damage, Ammo count, and Description of the weapon. Each weapon have its own id because it is easier for the coders to get the item that player wants to upgrade and add or remove it from the weapon inventory. There is a method in itemDataBase class that is call getItemById to achieve this.The Description is to let the player know what the weapons can do to the enemy. Some weapon have special affect on the enemy such as the Laser, which can break through shields. Others such as cannon will only does damage to the health of the enemy.
# Upgrade weapons
Weapon Upgrade can be done in the shop by go to each town in the map. 
 