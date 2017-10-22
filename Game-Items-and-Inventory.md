All code for the classes Inventory and GameItem can be found in Assets/Globals/Inventory.cs. 
# Inventory
An inventory contains a List of type GameItem[], and the functions AddItem and RemoveItem. Once an item is placed in an inventory, it remains there even when its quantity reaches 0. When AddItem is called passing in a GameItem that exists in the GameItem[] List but has a quantity of 0, the quantity will be increased instead of having a new object being added to the List.
# GameItem
GameItem is an abstract class. The various child classes differ from each other in terms of their stackability, as well as various attribute identifying strings.  
The various children of the GameItem class are: Consumable, CrewWeapon, ShipWeapon, and Ammunition.