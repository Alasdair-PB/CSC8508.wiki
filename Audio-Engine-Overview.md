# FMOD Installation Guide
Short guide on how to install FMOD with the Third Party directory of the project.
Let me know if anything is unclear or needs amending.

Note: You will need the AudioEngine branch or main once the Audio Engine has successfully been merged

1. Go to the FMOD website and make a free account (https://www.fmod.com)
2. Go to downloads page and select 'FMOD Engine'
3. Select windows(Non-UWP) - I have opted to use the current stable build (2.03)
4. Run CMAKE, you will receive an error to say FMOD could not be located, but an empty 'ThirdParty' folder will now be in the root directory
5. Run the FMOD installer downloaded in step 3
6. Select the 'ThirdParty' Folder as the installation location
7. Re-run CMAKE
8. Open the Project

# Audio Engine Class

The Audio Engine is fairly basic in purpose. It acts as the interface with the FMOD API, and is mainly interacted with by the Audio Components.
The Engine is a singleton class meaning each audio component can automatically reference it and can easily be instantiated at game start.

**You will rarely interact with this class.**