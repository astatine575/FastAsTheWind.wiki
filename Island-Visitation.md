# UI Text Elements
InteractionsText: altered by several objects in this scene, and is meant to give game flavor based on the character's actions.
GoldCount: Displays the player's amount of gold.
RelevantStatCount: Is currently always blank.
# Canvas
Contains the script VisitationManager.cs, which sets inactive whichever child buttons of MainPanel correspond to PlayerStatus.VisitingIsland's true boolean functions (hasBlacksmith, hasArchetier, etc.).
## Child: MainPanel
Contains buttons (some of which may be set inactive by VisitationManager.cs) which, upon clicking, will call a function in the island's IslandAttributes (probably a child of IslandAttributes) script. For most islands, all buttons will simply lead to the corresponding panel, but code allows for the potential to change or add to the buttons' effects.
## Children: market, shipwright, tavern, blacksmith, gunsmith, archetier, and wardsmith panel
Market: Player can restock supplies, leading to ResourcePurchasePanel, buy items, leading to GIPurchasePanel, or return to MainPanel.
Shipwright: Player can repair their ship for 1 gold per health point below 100, or return to MainPanel
Tavern: In Valencia, rumors can be gathered, leading to the beginning of a quest and the opening of a new button in MainPanel. There is also a special info button, allowing the player to "ask around" for specific info and progress in a quest. Player can also simply return to MainPanel.
Blacksmith: Currently no functionality beyond returning to MainPanel.
