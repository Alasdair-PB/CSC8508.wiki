## Overview

The scenes system is based on scenes seen in game engines like Unreal and Unity: They act as dividers between different game environments. They hold the game objects specific to their scene as well as pointers to any scene-specific renderers. 

## Scene Class

The scene class should be inherited by all game scenes. It provides the `OnLoad()`, `Update()`* and `OnUnload()` functions.

\* While the load and unload functions are called by the scene manager, update is not and needs to be called by the game loop.

# WIP NOT DONE WILL COME BACK TO IN A SEC