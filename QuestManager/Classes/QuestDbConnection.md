The IQuestDbConnection is essentially the blueprint for how a developer can connect to and manage a database. Currently the only implementation is QuestDbConnection which interacts with quest data stored in a JSON file.

### Constructor
Requires `IOptionsMonitor<DbConnectionOptions>` for configuration. The database path is always read from configuration — quests are cached in memory on first access and the cache is cleared automatically when configuration changes.

### Methods
SaveQuestDbChanges: Serializes quest data and writes it to the JSON file. Creates a `.Old.json` backup before each write.

SaveDbBackup: Creates a backup of the existing database data before an override.

GetAllQuests: Retrieves all quests from the JSON file. Creates the file if it does not exist.

OverwriteAllQuests: Replaces all quests in the database with the provided list.

GetQuest: Retrieves a specific quest by ID.

UpdateQuest: Updates a single quest in the database.

UpdateQuests: Updates a list of quests in the database.

CreateQuest: Creates a new quest with a generated ID.

CreateQuests: Creates multiple quests with generated IDs.

DeleteQuest: Deletes a specific quest by ID.

DeleteQuests: Deletes a list of quests from the database.

### File Synchronisation
Access to the JSON file is coordinated using a named `EventWaitHandle` (`JJMGquestDbWaitHandle`) so that multiple processes reading the same file do not conflict.
