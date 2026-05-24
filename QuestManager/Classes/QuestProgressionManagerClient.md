The QuestProgressionManagerClient manages the progression of quests for a player. It reads quest definitions from the database via the QuestManagerClientApi and merges them with the player's saved progression data.

### Properties
AutoSave: When true, player quest data is saved automatically after each update.

### Methods
Start: Reads player quest data from the save file, reads all available quests from the database via the client API, merges them (preserving player progression), and saves the result.

Update: Measures quest progression based on the provided measurement updates and evaluates prerequisites.

AcceptQuestOutcomes: Returns all outcomes for completed quests and marks them as accepted so they are not returned again.

UpdateQuestPrerequisite: Updates quest prerequisites based on the provided value. Targets all quests if no ID is provided, or a specific quest if an ID is given.

RepeatQuest: Initiates the repetition of a completed quest, resetting its measurements for a new run.

GetQuestByID: Retrieves a quest by its ID.

GetAllQuests: Retrieves all quests currently held in the player progression data.

GetAllActiveQuests: Retrieves all quests in the ACTIVE state.

GetAllCurrentQuests: Retrieves all quests in the CURRENT state.

GetAllCompleteQuests: Retrieves all quests in the COMPLETE state.

GetAllFailedQuests: Retrieves all quests in the FAILED state.

GetQuestsByState: Retrieves all quests matching the specified QuestState.

#### File Operations
ReadPlayerQuestDataFromSaveFile: Reads player quest data from the JSON save file.

SavePlayerQuestData: Saves player quest data to the JSON save file.

SaveBackupPlayerData: Creates a backup of the player's quest data before a write.

DbQuestToQuestProgressionMerge: Merges quests from the database into existing player quest data, preserving player-side progression while accepting structural changes from the database.
