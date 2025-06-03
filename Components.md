# NetworkInteractable
The NetworkInteractable is a class provided by this unity package to make it as easy as possible to quickly create fully interactive (physics) objects that can be interacted with by all players that are connected to the host.
when adding a NetworkInteractable to your object through the editor menu provided by the package, a menu will pop up if there is no form of XRInteractable script already on your game object. 
[[Pasted image 20250603143938.png]]

This menu will show every class that derives from XRBaseInteractable in the XRInteraction toolkit. Once the NetworkInteractable has been added you are able to change some settings on the component.
![[Pasted image 20250603144127.png]]

Should Unlock When Dropped is turned on by default. This setting determines whether the object should be able to be interactable once dropped by its owner. This may be useful for things like minigames where players are on their own teams.
Unparent on spawn will remove any parent from the game object once it has been spawned in.

# LobbyManager
The LobbyManager class is a class that manages lobbies. It has functions to create, join and leave lobbies. Whether the lobby is local or online is determined in the multiplayer settings menu.
## Creating a lobby
First, you must set the settings of the lobby you wish to create or join. This includes the following.
* Lobby Name
* Lobby Password (only relevant in online lobbies)
* Maximum Players
To create a lobby, you can call `LobbyManager.Instance.CreateLobby()`. This function is asynchronous so make sure that you await it.

> [!Warning]
> If you are attempting to use the online lobby functionality, please ensure that your project is connected to the unity cloud and has the lobby and relay services setup and enabled.