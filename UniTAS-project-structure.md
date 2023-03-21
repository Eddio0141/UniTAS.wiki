# Project directories
In the root directory, UniTAS contains all projects related to the plugin / patcher of UniTAS

|- UniTAS\
|---- Plugin (the BepInEx plugin side of UniTAS)\
|---- Plugin.Tests (tests for the plugin)\
|---- Patcher (the BepInEx patcher side of UniTAS)\
|---- Patcher.Tests (tests for the patcher)

# UniTAS plugin project structure

|- Exceptions (custom exceptions the plugin can throw)\
|- Extensions (classes for giving new functionality as a c# extension)\
|- Implementations (classes implementing functionality for the plugin, other unrelated classes shouldn't directly reference modules in here)\
|- Interfaces (abstract classes / interfaces / attributes that you can use and implement to use those functionalities, such as IOnUpdate to get invokes every frame)\
|- Models (types that you can instantiate and use in the plugin as you need)\
|- Patches (all harmony patch implementations)\
|- Services (some type that's usually an interface that you can use in the constructor and get the correct implementation via dependency injection for usage)\
|- Utils (static classes containing methods that's useful)

# UniTAS patcher project structure
Patcher follows mostly the same format as the plugin but it has an extra `Shared` directory which contains classes available for the plugin to access such as tracking information gained from the patcher side