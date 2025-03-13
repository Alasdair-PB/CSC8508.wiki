# EOS Installation Guide
Guide on how to install EOS with the Third Party directory of the project.

1. Go to the Epic Online Services website (https://onlineservices.epicgames.com/en-US/sdk)
2. Scroll down and download the EOS SDK (SDK type: C SDK)
3. Create file in 'ThirdParty' folder called 'EOS'
4. Extract the contents of the downloaded folder into this 'EOS' folder

_The installation location should look like '..\CSC8508\ThirdParty\EOS'_

5. If there is an issue with EOSSDK-Win32-Shipping.dll and EOSSDK-Win64-Shipping.dll being vacant, move them from the bin in the EOS SDK (..\CSC8508\ThirdParty\EOS\SDK\Bin) and put them in the main project's debug folder (..\CSC8508\x64\Debug)

Run CMAKE

Open the Project

# Initialisation class

The EOS service set up on the group's account is initialised and linked through the use of the product Ids and client credentials. The user is then logged in using the EOS_Auth_Credentials and EOS_Auth_LoginOptions handles, paired with EOS_Auth_Login to log the user into their account, and be allocated their unique identifier.

## Functions

### **StartEOS()**

Initialises the project and uses EOS_Platform_Create to link the code to the Epic Online services lobby.

### **LoginAnonymous()**

Uses EOS_Auth_Login to set up an authentication handle which will allow the user to eventually log in.

### **OnAuthLoginConnect()**

Handles the completion of the anonymous login. It retrieves an authentication token which can then be used to log the user in.

### **OnConnectLoginComplete()**

Handles the completion of the EOS connect login by providing a valid user ID.

### **GetPlatformHandle()**

Returns the EOS platform handle.

### **GetLocalUserID()**

Returns the local user ID.

# Lobby Creation Class
The user can create a lobby through using the EOS_Lobby_CreateLobbyOptions handle. This determines the characteristics of the lobby, such as:
- The name
- The maximum number of members
- The permission level

Once created, the EOS_HLobbyModification handle can be paired with attribute data to update the lobby and give it a value that will be used to locate it within a query of all the lobbies.

## Functions

### **CreateLobby()**

Creates lobby and makes the current user the owner.

### **OnLobbyCreated()**

Callback function that edits the newly made lobby to provide it with an attribute that potentially be searched for when searching for lobbies.

### **OnLobbyUpdated()**

Callback function to show if lobby was successfully updated or not.

### **GetLobbyHandle()**

Returns the lobby handle.

# Lobby Search Class
Class that enables the user to use a lobby ID to search for an active lobby.

> Errors related to attribute-based searches have been highlighted by other programmers, with no solutions identified and no bugs resolved, making it difficult to show all available lobbies

## Functions

### **CreateLobbySearch()**

Gets a target lobby ID from the user and searches the organisation to find a lobby with a matching ID.

### **OnFindLobbiesComplete()**

Gets the data from the lobby search and outputs all important data about the lobby:
- Lobby ID
- Max players
- Owner ID
- Player IDs

### **GetLobbySearchHandle()**

Returns the lobby search handle

### **GetLobbyDetailsHandle()**

Returns the lobby details handle.

### **GetLobbyMemberIds()**

Returns all the ids of the members in the current lobby.

# Lobby Interaction Class
The interaction class includes the ability to join and leave lobbies.

## Joining Lobbies
The user can join a lobby by making use of the handle set up in the lobby search class. Using EOS_Lobby_JoinLobbyOptions with this handle will allow the user to join the lobby, given that it is not full.

## Leaving Lobbies
As the user can only exist in one lobby at a time, and since the user's details persist after closing the program, leaving lobbies is important. EOS_Lobby_LeaveLobbyOptions uses the user's Id as well as the Lobby's Id to remove them from that lobby.

## Functions

### **JoinLobby()**

The user joins the lobby they found using the lobby search handles.

### **OnJoinLobbyComplete()**

Callback function to determine if join was successful or not.

### **LeaveLobby()**

Leaves the lobby that the user is currently in.

### **OnLeaveLobbyComplete()**

Callback function to determine if the leave was successful or not.

### **FetchLobbyMembers()**

Returns all the IDs of the other lobby members, important for transferring IPs and ports for Enet transmission.

# IP transmission Class
To enable the users to communicate with each other through Enet, their IP addressed need to be provided to each other. This is done through EOS' P2P packet switching system.

> IP transmission needed due to EOS using identifiers rather than IP addresses for sending and receiving packets 

## Sending Packets
Packets are sent using a specified socket and various EOS_P2P_SendPacketOptions. The IP address of the user is formatted correctly in 4 bytes, and sent to the recipient using their identifier.

## Receiving Packets
The packet with the IP address is then received on the other user's end, is converted into a valid IP, then printed in the console.

## Functions

### **SendPacket()**

Sends the current IP address to the specified EOS user ID.

### **ReceivePacket()**

The user receives the packet from the sent user, which is then printed.
