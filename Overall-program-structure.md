This page is a work in progress. You can help by contributing to the page.

The goal of this page is to provide an abstract overview of the components that make up (Open)RCT2, and how they fit together and/or communicate.

## Entry Point

The main entry point for non-Windows systems (Windows instead uses its own DLL proxy) is located in the `Cli.cpp` file. The `main` function here calls `CommandLine::HandleCommandDefault` which handles a few simple commands (`about`, `help`) and sets some defaults for global variables like if the game should run in headless mode and paths where game data can be found. Once it checks that all of that happened properly it sets the game to run headless with no graphics (because no graphics have been loaded yet) and creates the game context by calling `CreateContext`.

## Game Context (services)

The game context is comprised of 3 main components: `PlatformEnvironment`, `AudioContext`, and `UiContext`. The `PlatformEnvironment` informs OpenRCT2 in how to go about loading paths depending on the OS environment it's running in. `AudioContext` handles playing music and sound effects. `UiContext` handles the window or screen that OpenRCT2 is presented on. The default context that is created has dummy audio and ui contexts, and is returned.

## Game Initialization & Launch

### Initialization

After the context is created we can call `RunOpenRCT2` which will try to `Initialise` and then `Launch` the game.

`Initialise` handles a lot of stuff but the most prominent things it handles are creating the exception handling, creating the `AssetPackManager`, creating the window, makes sure things are loaded that need to be, initializes `Audio`, copies files, initializes all viewports, initializes the context, sets the active scene, and initializes repositories and the script engine.

<details>
  <summary>click for full list</summary>

- creating the exception handling
- whether to show a changelog
- handles configuring the language
- gets or prompts for the installation path of RCT2
- creating the `AssetPackManager`
- creating the `DiscordService` if enabled
- issuing various warnings
- creating the window
- ensuring the user content directories exist
- initializes `Audio`
- populates audio devices
- initializes ride sounds and info
- sets whether game sounds are on or off
- initializes the chat
- copies original user files
- loads the base graphics
- initializes lighting fx
- initializes all viewports
- initializes the context
- sets the active scene
- initializes the repositories
- initializes the script engine
</details>

### Launch

If `Initialise` completes with no error and returns `true` the we can `Launch` the game. First we check to see if there is a new version of the game so we can inform the player if there is. Then, we switch to the startup scene which by default is set in `OpenRCT2.cpp` to `StartupAction::Title`. If the game is running in headless mode, then `StartupAction::None` or `StartupAction::Open` are the only actions. Otherwise, depending on the startup action we will decide what scene to load and set it as the active scene and initialize the game networking. By default the title scene is chosen.

## Object Loading

Every save file has a list of all objects that are required for the scenario. Objects are split into 11 different types. There is a maximum number of objects for each type that can be loaded in each save. When the game first starts it creates an installed objects list of all available objects that are in the object folder. When a save is loaded it checks the installed objects list for a location of the object and loads it. Every object has a checksum to prevent corruption issues. The checksum is checked every time an object is loaded. For more information about the object structure see [[Objects]].
