Short guide on how to install FMOD with the Third Party directory of the project.
Let me know if anything is unclear or needs ammending.


1. Go to the FMOD website and make a free account (https://www.fmod.com)
2. Go to downloads page and select 'FMOD Engine'
3. Select windows(Non-UWP) - I have opted to use the current stable build (2.03)
4. Run CMAKE, you will receive an error to say FMOD could not be located, but an empty 'ThirdParty' folder will now be in the root directory
5. Run the FMOD installer downloaded in step 3
6. Select the 'ThirdParty' Folder as the installation location
7. Re-run CMAKE
8. Open the Project