The QuestProgressionManagerClient is designed to manage the progression of quests for a player. It interacts with quest data stored in a JSON file and merges it with quests retrieved from a database. Currently this manager utilizes Newtonsoft.Json for JSON serialization and deserialization though in future will be expanded to allow reading data from different locations.

#### Methods
Start:
Reads player quest data from the save file.
Reads all available quests from the database.
Merges quests retrieved from the database with the existing player quest data.
Saves player quest data to the save file.

Update:
Measures quest progression based on the provided measurement updates.
Updates quest prerequisites.

AcceptQuestOutcomes:
Retrieves quest outcomes for all complete quests.

UpdateQuestPrerequisite:
Updates quest prerequisites based on the provided update.
Supports updating prerequisites for a specific quest if an ID is provided.
Quest Retrieval Methods

GetQuestByID:
Retrieves a quest by its ID.

GetAllActiveQuests:
Retrieves all active quests.

GetAllCompleteQuests:
Retrieves all complete quests.

GetAllCurrentQuests:
Retrieves all current quests.

GetAllFailedQuests:
Retrieves all failed quests.

#### Internal Methods
UpdateInternalPrerequisite:     
 Updates an internal quest prerequisite based on completion status.

MeasureQuestProgression:        
Measures quest progression based on measurement updates.

RepeatQuest:        
Initiates the repetition of a completed quest.

##### File Operations
ReadPlayerQuestDataFromSaveFile:        
Reads player quest data from the JSON save file.

SavePlayerQuestData:        
Saves player quest data to the JSON save file.

SaveBackupPlayerData:       
Creates a backup of the player's quest data.

ReadAllAvailableQuestsFromDb:       
Reads all available quests from the database.

DbQuestToQuestProgressionMerge:     
Merges quests retrieved from the database with existing player quest data.