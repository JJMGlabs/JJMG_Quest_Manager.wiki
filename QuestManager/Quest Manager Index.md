The Quest Manager is composed of multiple libraries that target different aspects of quest management In order to target different use case. The principal is that a user can be either a ``Developer`` who is responisble for creating quests or a ``User`` who will progress through the quests in the Developers application. 
For each of these use cases a library(DLL) has been created using shared libraries with resources common to each.

## Quest Manager Libraries

### Quest Manager
This DLL targets ``Developers`` control in the Quest Manager. The code here is used to create quests and questlines. This will not usally be used by a ``User`` unless the application needs to give them control over creation of quests (Instead use the QuestManagerClientAPI).

The IQuestDbConnection is the blueprint for any type of database connection, a json file is the likely default, but much more complex DB connections can be achieved by making different implementations of the same API.

A ``Developer`` Should not be using the Quest Manager to test the Quests they created but instead use a QuestProgressionManager where the Quest Progression Client that Manager Targets points to the same data.
### QuestManagerClientAPI
This project is where any code that allows ``Users`` to access data created by a ``Developer`` is placed. The code here is very similar to QuestManager but allows read only access from the application. Currently the Quest manager is not (and should not be) called directly from the Progression Manager.

The reasons for code being here would include:

- You want to prevent any access by ``Users`` to management of quest data.
- You want to host an API online for a shared source of quest information.
- Your application will not be responsible for editing the game quests, so will be read only

#### Index
[DbConnectionOptions](https://github.com/JJMGlabs/JJMG_Quest_Manager/wiki/DbConnectionOptions)

[QuestDbConnection](https://github.com/JJMGlabs/JJMG_Quest_Manager/wiki/QuestDbConnection)

### QuestProgressionManager
The Quest Progression Mangers role is to manage ``Users`` progression through quests created by a ``Developer``. Currently this progress is saved into a file which similar to the quest database itself will hold a record of quests. the difference being that certain progression related properties in both the quest and sub objects will be filled with data which belongs explicitly to that users file.

The Progression Manager will typically call the QuestManagerClientApi in order to access the database A ``Developer`` has made, though this can be replaced by a direct call to an API for online systems(not currently implemented)

#### Index
[QuestProgressionManagerClient](https://github.com/JJMGlabs/JJMG_Quest_Manager/wiki/QuestProgressionManagerClient)


### QuestManagerSharedResources
The shared resources library is primarily focused on the data model and constants shared between all other libraries. It is intended that no major quest management logic should be written here.

#### Index
[Model](https://github.com/JJMGlabs/JJMG_Quest_Manager/wiki/ModelIndex)

### QuestManagerTests
The Quest Manager Tests are a start in creating a suite of tests for all Quest Manager libraries so that the code might in future be checked by a CI pipeline