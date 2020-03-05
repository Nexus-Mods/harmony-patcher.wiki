# Change log

### Vortex 1.2.0 - Harmony-Patcher 0.2.1
**Bugfixes**
* Unhandled exceptions when attempting to restore backups
* Assembly backups are now removed correctly
* VIGO patch function was not removed correctly in some cases
* Logging debug information was being logged as an error instead
* Issue where Unity assemblies could not be resolved which would cause VIGO to fail the build process
* Fixed several build issues related to the user's local environment
* Fixed issues with UMM API obfuscation
* Multiple minor bug fixes (too many, and not important enough to enumerate)
* VIGO will no longer rebuild itself every time a harmony patched game is activated

**Enhancements**
* Allow extensions to define a custom mods path
* Simplified patching process (Can now add/remove the patch on deploy/purge)
* Added ability to add a load order page inside Vortex to control the order in which mods are loaded into the game
* Enhanced the harmony mod loader to sort detected mods according to a load_order.txt file based inside the mods directory (if it exists)
* Enhanced VIGO build process to query the target game and build itself against the game's assemblies directly.
* Downgraded target framework version to allow support for older games
* Patcher component can now be used to query an assembly's dll references - useful if a game extension needs to behave differently when a certain dll is referenced
* Patcher component is now able to query a game assembly's target framework version
* Improved parsing functionality for setting files
* Allow game extensions to define whether they wish to use VIGO or not
* Added an optional consent dialog which can be used by game extensions to inform users that their game assembly needs to be patched
* (Some performance improvements)
