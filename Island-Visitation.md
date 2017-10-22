# UI Text Elements
InteractionsText: altered by several objects in this scene, and is meant to give game flavor based on the character's actions.  
GoldCount: Displays the player's amount of gold.  
RelevantStatCount: Is currently always blank.  
# Canvas
Contains the script VisitationManager.cs, which sets inactive whichever child buttons of MainPanel correspond to PlayerStatus.VisitingIsland's true boolean methods (hasBlacksmith, hasArchetier, etc.).
## Child: MainPanel
Contains buttons (some of which may be set inactive by VisitationManager.cs) which, upon clicking, will call a method in the island's IslandAttributes (probably a child of IslandAttributes) script. For most islands, all buttons will simply lead to the corresponding panel, but code allows for the potential to change or add to the buttons' effects.
## Children: market, shipwright, tavern, blacksmith, gunsmith, archetier, and wardsmith panel
Market: Player can restock supplies, leading to ResourcePurchasePanel, buy items, leading to GIPurchasePanel, or return to MainPanel.  
Shipwright: Player can repair their ship for 1 gold per health point below 100, or return to MainPanel.  
Tavern: In Valencia, rumors can be gathered, leading to the beginning of a quest and the opening of a new button in MainPanel. There is also a special info button, allowing the player to "ask around" for specific info and progress in a quest. Player can also simply return to MainPanel.  
Blacksmith: Currently no functionality beyond returning to MainPanel.  
Gunsmith: Player can choose to buy cannonballs, leading to GIPurchasePanel, or return to MainPanel.    
Archetier: Currently no functionality beyond returning to MainPanel.  
Wardsmith: Currently no functionality beyond returning to MainPanel.  
## Child: DialoguePanel
Upon having Setup(0) called, will start displaying a dialogue tree and going through it as the player selects dialogue options, based on whatever dialogue tree is loaded into DialogueManager.dScript. New buttons are created and destroyed as the player moves through sets of dialogue options. When the dialogue is concluded, panel will close and the previous open panel will be opened.
## Child: ShopPanel
Contains button Back, which will return the player to MainPanel. Its script ShopPanelManager.cs will receive the island's shop inventory (given in IslandAttributes script) and create buttons corresponding to each item. Those created buttons will lead to GIPurchasePanel.
## Children: GIPurchasePanel and ResourcesPurchasePanel
Each panel is identical, except that GIPurchasePanel bases cost and result of purchasing on a GameItem object that is passed to its script, while ResourcesPurchasePanel is only concerned with resources. Each has four buttons to increase or decrease the amount the player wishes to buy and a purchase button to receive that much of the item in exchange for the specified amount of gold.
