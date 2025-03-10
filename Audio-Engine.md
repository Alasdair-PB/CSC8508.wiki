# FMOD Installation Guide
Short guide on how to install FMOD with the Third Party directory of the project.
Let me know if anything is unclear or needs amending.

Note: You will need the AudioEngine branch or main once the Audio Engine has successfully been merged

1. Go to the FMOD website and make a free account (https://www.fmod.com)
2. Go to downloads page and select 'FMOD Engine'
3. Download windows(Non-UWP) - I have opted to use the current stable build (2.03)
4. Run CMAKE, you will receive an error to say FMOD could not be located, but an empty 'ThirdParty' folder will now be in the root directory
5. Run the FMOD installer downloaded in step 3
6. Select the 'ThirdParty' Folder and rename the root folder to 'FMOD'
> The installation location should look like this - '..\CSC8508\ThirdParty\FMOD'
7. Re-run CMAKE
8. Open the Project

# Opus Installation Guide
Trying to install Opus with CMake is bit of a minefield so creating the batch (.bat) file you see in the main directory is the best method I could come up with.

1. Pull the must up-to-date branch containing the Opus/VOIP source code
2. double click opus_install.bat (do not move the file from the main directory)
3. Open the third party and verify the contents of the Opus Libraries
> A directory named 'opus_install' should contain the necessary libraries for building the project

> the other 'opus' directory contains the source code for Opus which may need to be modified for certain builds (eg PS5 build)

# Audio Engine Class

The Audio Engine is fairly basic in purpose. It acts as the interface with the FMOD API, and is mainly interacted with by the Audio Components.
The Engine is a singleton class meaning each audio component can automatically reference it and can easily be instantiated at game start.

**Note: You will rarely interact with this class.**

# Audio Object Class

The base class all audio components derive from. It derives from IComponent itself. 

Contains:
* Reference to the game objects transform
* Reference to the singleton Audio Engine
* Position vector of the object stored as a proprietary FMOD_VECTOR
* Velocity vector of the object stored as a proprietary FMOD_VECTOR
* Debug bool to display information on screen such as the FMOD_VECTOR(s)
* static method to convert <vector> to FMOD_VECTOR

**Note: You will rarely interact with this class**

# Source Component Class

Component all objects outputting sound will need.

Contains:
* Reference to the objects playback channel (aka audio track)
* Reference to the FMOD sound object
> Contains information regarding the audio file to use, the channel group, the playback state, and the playback channel
* Audio Source Directory which is hard coded at instantiation
* Volume float to control individual object loudness (Will be multiplied by global volume)
* Methods to Load, Play and Stop sounds
* Virtual update method to update the Position and Velocity vectors of the component and show debug information with each game tick

# Listener Component Class

Component all listening objects (players) will need.

Contains:
* Additional FMOD_VECTOR(s) for forward and up directions
* Listener index (this will always be 0) as each instance of the game will only have 1 listener(the player)
> Multiple listeners would be required for split-screen games where one game instance can have multiple listeners
* Virtual update method to update the Position, Velocity Forward & Up vectors of the component and show debug information with each game tick

