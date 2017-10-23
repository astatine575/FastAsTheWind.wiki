All code for the control of UI for battling is in the Assets/Combat/UI/ControlScript.cs.
# Controls during the battle UI
In the Battle User Interface, there are buttons for player to press on. Each button have different functionality such as using weapons, fire on enemy and flee from enemy.etc. Weapons can be use by open the inventory, and by clicking on the buttons in inventory, the player ship(or crew) can use that weapon to damage the enemy ship(or enemy crew).
# Button Fire
If a player is clicking on this button, player ship will attack the enemy ship, and reduces the health of the enemy ship. After player attacked, enemy will also take turn to attack. 
# Button Flee/return to world map
This button is initially texted as "Flee" at the beginning of the battle. If player does not want to fight the enemy, player can hit the flee button and will return the player back to the world map. However, when the player decided to battle the enemy, if player won, then the player will take the winning profit and return to map, else if player lose, then player will lose some money and resources and returned to the map.
  