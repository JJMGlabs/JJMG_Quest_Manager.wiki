The JJMG Quest Manager was developed to allow both the creation of quests/tasks and tracking progression in a game or simulation. Other elements of a quest system (sometimes called an RPG system) are intended to be added to this project to make it possible to manage saves games, inventory, perks and more.

The manager is designed with a few core principals which are applicable to all use cases:

- The manager will allow developers or if required end users access to a Manager UI to create quests and in future control many other aspects of the game.
- The manager can be plugged into any application and provide a very flexible range of features.
- The manager is compatible with most game engines or frameworks as a DLL e.g., Unity, Unreal, Godot.

## Decisions on Project Structure

Given that the manager may be used for very simple linier games or large branching online RPGs, decisions on the manager (even in the simple state it is available in at the time of writing) were made with consideration to provide the most flexible but simplest solution possible.

### Quest Manager

In the Quest Manager itself multiple choices were made to provide an independent library that could be added into any game or engine with little effort (beyond designing quests)

#### Use of a dynamic link library (DLL):
A DLL was chosen to have the manager keep as small of a footprint as possible without complicating the structure or cross platform support of a finished game. The reason multiple DLLs are involved is to separate the two main types of user interaction with the quest system, someone creating quests and someone who will progress through them. The structure and separate use case of each library can be found in the QuestManager Index

#### Use of .Net Standard:
The manager is built to target two of the most common game engines available currently Unity and Unreal engine. .Net Standard was chosen as the framework with C# as the language as it covers compatibility with C# applications, and will compile to a DLL which C++ applications can use.

#### Nuget Packages
A very limited number of packages were selected for the base solution, Newtonsoft Json was selected at version 13.0.1 to have maximum support for unity but still allow the use of the initial json database. The Options Pattern was added to support app settings for database access. Apart from NetStandard which is mentioned above, all other frameworks were added to support unit testing without any impact on the other projects.

#### Data Model Structure
The Quest Manager model went though many iterations before deciding on the current structure. A structure compatible with simple json data files that could be compiled down to encrypt-able strings for security or stored in online mongo db is what prompted the single root Quest object with sub object structure. Each quest is a separate object which can contain requirements, prerequisites or measurements. The way this model is used can be explored from the Model Index.

### Manager UI
The Manager UI is primarly intended to be used by developers to quickly arrange quests when developing a game. The UI is also designed to eventually allow simulation of the quests without having them run directly in the application.

#### Use of Blazor with MAUI:
Having already used C# for the front end it was originally intended to make the UI a traditional XML application but initial drafts showed that the most flexible approach would probably involve a more versatile framework. Blazor with MAUI was chosen since it allows of C# like the Manager UI and introduces html and css to handle styles which are more suited to expanding on the style. It also makes possible support for the UI across multiple platforms such as Web, Windows, Android and IOS. The use of a web framework makes migrating to others less difficult.