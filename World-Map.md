# **PlayerShip**
The object controlled by the player. Contains scrip PlayerController.cs, which handles this scene's text displays, movement, rotation of the sprite, resource depletion, random encounters, rewards for the end of combat, and transitioning to the scene IslandVisitation.
## Child: Main Camera
No properties beyond those given by default by Unity. Set as child to PlayerShip so that it will move with the player.
## Child: ShipSprite
No properties beyond those given by default by Unity. Set as child to PlayerShip so that it will move with the player.
## Child: DiscoverRadius
A trigger circle collider that triggers a fade-out text alert upon approaching an island the player has not yet approached. Contains script DiscoverRadius.cs that handles this case.
## Child: VisitingRadius
A circle collider of radius smaller than DiscoverRadius. Contains script VisitingRadius.cs, which upon entering an island's collider will allow PlayerController.cs to transition to the IslandVisitation scene and update the global variable PlayerStatus.VisitingIsland to the specific island object.

# **Canvas**
## Children: UI Text Elements
(All are handled by PlayerController.cs, attached to object PlayerShip)  
IslandID: Displays the name of the island the player is currently nearby (is blank if there is no nearby island), handled by PlayerController.cs.    
GoldCount: Displays how much gold the player owns.  
ResourceCount: Displays how many resources the player owns.  
DeathMessage: Displays nothing, unless the player runs out of resources (thereby losing the game).  
EnterPrompt: Tells the player how to enter the town (displays nothing if IslandID isn't displaying anything).  
EventText: Displays the message "Discovered [town name]!" upon approaching a town the player hasn't approached before, which then fades away.  
## Child: StatMenuMain
A simple panel with four buttons, which upon clicking will lead the player to the following panels or deactivate the panel. Opened by PlayerController.cs by pressing tab.
## Child: StatMenuInventory
Contains several UI Text Elements: GoldTitle and ResourcesTitle simply display the words "Gold" and "Resources", respectively; GoldCount and ResourcesCount display the player's current amount of gold and resources, respectively; Inventory merely displays the word "Inventory".  
Contains a script InventoryManager.cs, which creates buttons (InventoryItemPrefab) as children of InventoryLayoutPanel corresponding to each item in the player's inventory (PlayerStatus.Inventory.inventoryList), and sets the values of GoldCount and ResourcesCount.  
Clicking on an InventoryItemPrefab button will lead to StatMenuDetails, passing in the appropriate values.
InventoryLayoutPanel: Has as a property a grid layout group, which positions all buttons created by InventoryManger.cs in a grid layout.  
BackButton: Returns to StatMenuMain.
## Child: StatMenuShip
Near identical to StatMenuInventory, except the text elements are named differently and refer to different values, while its script ShipMenuManager.cs creates buttons in ArmamentsLayoutPanel to correspond to the ship's weapon slots (PlayerStatus.Ship.weaponSlots). 
Clicking on an ArmamentsItemPrefab button will lead to StatMenuDetails, passing in the appropriate values.
## Child: StatMenuCrew
As there is no implementation of crew as of yet, this panel has only a back button and a UI Text Element.
## Child: StatMenuDetails
Contains a UI Text Element, created using the variables of the GameItem object passed into its ItemDetailsManager.cs script.  
Contains a button BackButton, which will return to the StatMenuInventory panel.  
Contains a button Drop, which is currently set active until it can be implemented.  
## Child: SaveMenu
SaveMenu is not connected to the other panels; it is accessed by pressing exit on the keyboard, and allows the user to save the game or close the menu.

# Islands
Group of all island objects, each of which has the script IslandAttributes.cs, or a script containing a child class of IslandAttributes. The IslandAttributes scripts determine many attributes of the IslandVisitation (explained in detail in Island Visitation wiki page)