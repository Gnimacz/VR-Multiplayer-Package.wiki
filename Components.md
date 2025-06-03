# NetworkInteractable
The NetworkInteractable is a class provided by this unity package to make it as easy as possible to quickly create fully interactive (physics) objects that can be interacted with by all players that are connected to the host.
when adding a NetworkInteractable to your object through the editor menu provided by the package, a menu will pop up if there is no form of XRInteractable script already on your game object. 
[[Pasted image 20250603143938.png]]

This menu will show every class that derives from XRBaseInteractable in the XRInteraction toolkit. Once the NetworkInteractable has been added you are able to change some settings on the component.
[[Pasted image 20250603144127.png]]

Should Unlock When Dropped is turned on by default. This setting determines whether the object should be able to be interactable once dropped by its owner. This may be useful for things like minigames where players are on their own teams.
Unparent on spawn will remove any parent from the game object once it has been spawned in.

# LobbyManager
The LobbyManager class is a class that manages lobbies. It has functions to create, join and leave lobbies. Whether the lobby is local or online is determined in the multiplayer settings menu.
## Creating a lobby
First, you must set the settings of the lobby you wish to create or join. This includes the following.
* Lobby Name (Done through `LobbyManager.Instance.SetLobbyName`)
* Lobby Password (only relevant in online lobbies. Done through `LobbyManager.Instance.SetLobbyPassword`)
* Maximum Players (Done through `LobbyManager.Instance.SetLobbyMaxPlayers`)
To create a lobby, you can call `LobbyManager.Instance.CreateLobby`. This function is asynchronous so make sure that you await it.

> [!Warning]
> If you are attempting to use the online lobby functionality, please ensure that your project is connected to the unity cloud and has the lobby and relay services setup and enabled.

## Joining a lobby
To join a lobby, you can call `LobbyManager.Instance.JoinLobby`. This function takes a Room ID and an optional password. In the case of the local lobby it will be the LocalRoomCode variable that is inside of the object returned by the CreateLobby function. In the case of an online Lobby the Room ID should be set to the code that can be found within the OnlineLobby variable that is returned in the object by the CreateLobby function. This code should be the lobby's ID (OnlineLobby.Id). For more details see the [Offical Documentation from Unity on lobbies](https://docs.unity.com/ugs/manual/lobby/manual/unity-lobby-service) 

## Leaving a lobby
To leave a lobby you can call `LobbyManager.Instance.CloseLobby`. This will shut down the online functionality. If you have the start in singleplayer option enabled. A singleplayer session will automatically be started.

# Networked VR Origin
The networked VR Origin is a modified version of the default XR Interaction Toolkit VR Origin. It has some features that automatically network it for you. You can add this by going to `GameObject > XR > XR Origin (Networked)`
If you so desire you can of course create a custom network VR player. Either with the included script (VRPlayerReference.cs) or by writing your own script from scratch. If you chose to do this it is recommended to take a look at how the package handles this first. Please do keep in mind that when doing this you will not be able to rely on the [NetworkManager](https://docs-multiplayer.unity3d.com/netcode/current/components/networkmanager/) created by the plugin and will have to create your own in the scene.