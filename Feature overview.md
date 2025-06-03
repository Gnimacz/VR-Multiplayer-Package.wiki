## Multiplayer Menu
The multiplayer menu is a new item that will appear in the unity toolbar once the package has been installed

[[unity-toolbar-image.png]]

This will lead you to the settings for this package

[[Pasted image 20250603135811.png]]

This window contains the following settings
- Use Online Lobby.
	- By default this is set to false. This means that a local lobby will be created. These can only be connected to through the LAN.
* Start in Single Player.
	* This option determines whether to start in a simulated single player mode. Under the hood it essentially hosts a local lobby without generating things like a room code. It is recommended to turn this off if you are simply starting the player in a menu.
* Show Debug Information.
	* This option determines whether debug statements should be printed. This is useful to see if something is going wrong with the package.

## GameObject Editor
The inspector has been changed too. Gameobjects now show whether they are networked and allow you to add some basic networking components to it with this menu. All other networking items are still accessible and can be added manually.

[[Pasted image 20250603140821.png]]

If the Button labeled "Add NetworkObject" is clicked, some more options will appear.

[[Pasted image 20250603140912.png]]

A [NetworkObject](https://docs-multiplayer.unity3d.com/netcode/current/basics/networkobject/) Component is automatically added. You can then add or remove some more components through this menu such as a [NetworkTransform](https://docs-multiplayer.unity3d.com/netcode/current/components/networktransform/) or a [NetworkInteractable](Components#NetworkInteractable).