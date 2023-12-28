The IQuestDbConnection is essentially the blueprint for how a developer can connect to and manage a database. Currently the only implementation of this is the QuestDbConnection which interacts with quest data stored in a JSON file. It includes methods for saving changes, creating, updating, retrieving, and deleting quests.

### Methods
Constructor:
Accepts an IOptions<DbConnectionOptions> parameter for configuring the database connection.
If no JSON file location is specified, it uses app settings to determine the file path.

SaveQuestDbChanges:     
Serializes quest data and writes it to the specified JSON file.
Creates a backup of the existing JSON file before saving changes.

SaveDbBackup:       
Creates a backup of the existing Database data prior to override.

GetAllQuests:       
Retrieves all quests from the JSON file.
Creates the file if it doesn't exist.

OverwriteAllQuests:     
Overwrites all quests with the provided list of quests.

GetQuest:       
Retrieves a specific quest based on its ID.

UpdateQuest:        
Updates a specific quest in the database.

UpdateQuests:       
Updates a list of quests in the database.

CreateQuest:        
Creates a new quest with a generated ID.

CreateQuests:       
Creates multiple quests with generated IDs.

DeleteQuest:        
Deletes a specific quest based on its ID.

DeleteQuests:       
Deletes a list of quests from the database.

DeleteQuests:       
Deletes quests based on an array of quest IDs.