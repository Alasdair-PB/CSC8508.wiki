# EOS Installation Guide
Guide on how to install EOS with the Third Party directory of the project.

1. Go to the Epic Online Services website (https://onlineservices.epicgames.com/en-US/sdk)
2. Scroll down and download the EOS SDK (SDK type: C SDK)
3. Create file in 'ThirdParty' folder called 'EOS'
4. Extract the contents of the downloaded folder into this 'EOS' folder

_The installation location should look like '..\CSC8508\ThirdParty\EOS'_

Run CMAKE
Open the Project

# Initialisation class

The EOS service set up on the group's account is initialised and linked through the use of the product Ids and client credentials. The user is then logged in using the EOS_Auth_Credentials and EOS_Auth_LoginOptions handles, paired with EOS_Auth_Login to log the user into their account, and be allocated their unique identifier.

# Lobby Creation Class
The user can create a lobby through using the EOS_Lobby_CreateLobbyOptions handle. This determines the characteristics of the lobby, such as:
- The name
- The maximum number of members
- The permission level

Once created, the EOS_HLobbyModification handle can be paired with attribute data to update the lobby and give it a value that will be used to locate it within a query of all the lobbies.

# Lobby Search Class
> Errors related to attribute-based searches have been highlighted by other programmers, with no solutions identified and no bugs resolved, making it difficult to show all available lobbies
# Lobby Interaction Class
# IP transmission Class