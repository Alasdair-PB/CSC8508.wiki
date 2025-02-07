## Overview

The scenes system is based on scenes seen in game engines like Unreal and Unity: They act as dividers between different game environments. They hold the game objects specific to their scene as well as pointers to any scene-specific renderers. 

## Scene Class

The scene class should be inherited by all game scenes. It provides the virtual functions `OnLoad()`, `Update()`* and `OnUnload()`.

\* While the load and unload functions are called by the scene manager, update is not and needs to be called by the game loop.

## Scene Manager

The SceneManager class does two jobs: It holds a pointer to the current scene the game needs to update, and it holds the singleton instances of each different scene type. Since it's a majority-static class, it means that scenes are retrievable from any scope.

## Example code

**MainScene.h**
```
class MainScene : public Scene {
    void Update(float dt) override;
};
```

**main.cpp**
```
int main() {
    // Start up logic...
    auto* ms = new MainScene();
    SceneManager::SetInstance<MainScene>(ms);
    auto* ds = new DeathScene();
    SceneManager::SetInstance<DeathScene>(ds);

    // Game loop
    while (true) {
        // ...
        SceneManager::GetCurrent()->Update(dt);
    }

    // On player death event
    SceneManager::SetCurrentToInstance<DeathScene>();
}
```

In the start-up logic section, we're instantiating the game's scenes and then setting their instances. Each scene type has its own static pointer in the SceneManager class which should hold its singleton instance. This way, all scenes are accessible from all parts of the program.

In the game loop, we're grabbing the current scene from the SceneManager and calling its `Update()` function. The other virtual functions in Scene (`OnLoad()` and `OnUnload()`) are handled by the SceneManager inside its `SetCurrent()` function.

In the example event, on player death, we're changing the current scene to DeathScreen. DeathScreen is the type, not the instance. To get the singleton instance, we can use `SceneManager::GetInstance<DeathScreen>()`. However, in the example, we're using a shortcut function `SetCurrentToInstance<S>()` which gets the singleton instance of the input type S and sets it to the current.