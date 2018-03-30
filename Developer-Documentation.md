# Scripts


**CreateAssetBundles.cs:**  Adds a menu item to Unity that assists in creating asset bundles. Asset bundles are collections of game assets, which are stored in the database and accessed as needed to load individual or collections of game objects.

**LoadAsset.cs:** This script is used to load assetbundles from the database and extract their contents to display individual game assets on the screen.

**goToScene.cs:** script that changes the scene that is currently displayed to the user

**Login.cs:** Login script that checks if all the requirements in each field are met and then checks with the server if correct information has been submitted. If successful, you can proceed, else you can try again. This script is linked to Login.php

**planet.cs:** script for planets within the universe scene. Changes the color of the planet while it is being moused over, and has functions to return the data about the planet (owner, ID, description)

**Player.cs:** instantiates the player

**PlayerCam.cs:** makes the camera follow the player

**PlayerController.cs:** controls the player

**Registration.cs:** Checks each field and make sures that the requirements are met. Once all the fields met their requirements, data is then send to the server and stored in the database. This script is linked to Register.php.

**SaveAndExit.cs:** saves and exits the game

**gameController.cs:** script that brings up the pause menu and the inventory menu with key presses

**object_property.cs:** script that defines property of an object

**tempItemPlacement.cs:** temporary item placement script, currently hardcoded to place certain objects at the player’s current position.

**itemSelect.cs:** item selection script planned to be used later on, takes item from asset bundle and instantiates it

# Backend
## Server and Database:

**inc/Credentials.inc:** Contains all the database login information and the secret key and initial vector for encryption and decryption methods. This file is not shared and will not be shared in GitHub. 

**Login.php:** When the information is received from Login.cs, this script verfies and process the information, checks with the database and see if the information is correct, and sends a confirmation along with few other informations such as ID and username to Login.cs to create a session.

**Register.php:** Gets the information from Registration.cs, checks and verifies the information. Once it’s verified, the information is then submitted and stored in the database.

**GetUniverseInfo.php:** Returns all the worlds and its information in the universe.

## Network:

**PhotonNetworkManager.cs:** This is the main networking script. It connects to a Photon server, joins a room, and instantiates a player object on the screen.

**PlayerNetwork.cs:** Handles multiplayer interactions. The script disables camera and control scripts for non-local users, ensuring that users' views and controls do not conflict with one another.

