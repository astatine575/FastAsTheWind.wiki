# PlayerShip
The object controlled by the player. Contains scrip PlayerController.cs, which handles this scene's text displays, movement, rotation of the sprite, resource depletion, random encounters, rewards for the end of combat, and transitioning to the scene IslandVisitation.
## Child: Main Camera
No properties beyond those given by default by Unity. Set as child to PlayerShip so that it will move with the player.
## Child: ShipSprite
No properties beyond those given by default by Unity. Set as child to PlayerShip so that it will move with the player.
## Child: DiscoverRadius
A trigger circle collider that triggers a fade-out text alert upon approaching an island the player has not yet approached. Contains script DiscoverRadius.cs that handles this case.
## Child: VisitingRadius
A circle collider of radius smaller than DiscoverRadius. Contains script VisitingRadius.cs, which upon entering an island's collider will allow PlayerController.cs to transition to the IslandVisitation scene and update the global variable PlayerStatus.VisitingIsland to the specific island object.
