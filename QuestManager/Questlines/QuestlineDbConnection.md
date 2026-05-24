# QuestlineDbConnection

`QuestlineDbConnection` implements both `IQuestlineDbConnection` and `IQuestlineQuestRelationshipConnection`. It reads and writes questline metadata from a JSON file, and builds the questline quest graph from the quest database.

File access is coordinated using a named `EventWaitHandle` (`JJMGquestlineDbWaitHandle`).

### IQuestlineDbConnection Methods
GetQuestlines: Returns all questline metadata records from the database.

CreateQuestLine: Adds a new questline metadata record. Returns a ResponseStatus indicating success or failure.

WriteQuestLines: Replaces all questline metadata records with the provided list. Returns a ResponseStatus.

SaveDbChanges: Serializes and writes questline metadata to the JSON file.

### IQuestlineQuestRelationshipConnection Methods
GetQuestline: Builds and returns the questline as a list of quest paths. Each inner list is one possible path through the questline. The structure accounts for branching — a quest with multiple questline outcomes produces multiple paths.
