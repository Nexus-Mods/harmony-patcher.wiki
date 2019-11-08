Vortex extensions can import/require the “harmony-patcher” module as you do with any other npm module. The module currently exports a single function “runPatcher” which can be used to patch targeted game assembly.

<img src="https://staticdelivery.nexusmods.com/mods/2295/images/63/63-1573043804-1943318508.png" height="50%" width="50%">

The image above shows how to add the runPatcher function to your game extension. Please note we’re also defining a set of constants which we expect to use with the patcher, in this case we’re modding the “Untitled Goose Game”.

The runPatcher function expects 4 arguments:

*   The extension’s folder.
*   Path to the game assembly’s file (folder is sufficient for Unity3D games)
*   The entry point; the patcher function call will be injected right at the start of the provided method. (Must respect the ‘Namespace.Classname::Method’ format)
*   Boolean which tells the patcher whether we want to remove or inject the patcher.

<img src="https://staticdelivery.nexusmods.com/mods/2295/images/63/63-1573043886-1866336679.png" height="70%" width="70%">

In the case of “Untitled Goose Game” (UGG) we call the runPatcher function during our extension’s setup step which will attempt to patch the game assembly every time UGG game mode is activated inside Vortex; this is fine as the patcher will identify whether the game has already been patched and will not re-inject if the patch is present.

Choosing an entry-point for your game extension may be tricky and will differ between games but here are a few guidelines:

Most game developers usually follow the [singleton design pattern](https://en.wikipedia.org/wiki/Singleton_pattern) for things like Game Managers, Audio Managers, Animation Managers or even UI Managers; the primary aim is to find a class/object which is instantiated once at the beginning of the game, and hopefully persists throughout the game’s life cycle; that being said, avoid choosing methods which are invoked more than once - the patch call should only execute **once**. 

If the game is created using the Unity3D game engine, there’s a very good chance that the singletons are MonoBehaviour derived which means that the “Awake” and “Start” functions are perfect to inject the patch into.