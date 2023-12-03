# Quest

Quests represent a central entity in the quest manager. Each quest is independent and can be managed based on its state, priority, visibility, and tracking. Quests can be grouped into Questlines by making a quest a requirement for one that will precede it.

### Properties
Id: Unique identifier for the quest.

Name: Name of the quest.

Description: Description of the quest.

State: Current state of the quest (e.g., Active, Complete, Failed).

QuestPriority: Importance of the quest in terms of progression.

PlayerVisible: Indicates whether the quest is visible in the UI.

Tracked: Indicates if a player is actively tracking progression for this quest.

Repeatable: Indicates if this quest can be repeated.

QuestMeasurements: List of measurements associated with the quest.

QuestOutcomes: List of outcomes associated with the quest.

QuestPrerequisites: List of prerequisites associated with the quest.

### Methods

OverwriteData: Overwrites quest data with provided data.

SetQuestSubObjectIds: Sets unique identifiers for quest subobjects.

BeginRepeat: Initiates the repetition of the quest.

GetRepeatData: Retrieves data related to repeated instances of the quest.

AcceptQuestOutcomes: Accepts quest outcomes for a completed quest.

OverwriteNonClientModifiedData: Overwrites quest data excluding client-modified data.

OverwriteSubObjectList: Overwrites a list of subobjects (measurements, outcomes, prerequisites).

AddSubObject: Adds a subobject (measurement, outcome, prerequisite) to the quest.

FindAndReplaceSubObject: Finds and replaces a subobject in the quest.

RemoveSubObject: Removes a subobject (measurement, outcome, prerequisite) from the quest.

GetSubObjectList: Retrieves the list of a specific type of subobject.

SetSubObjectList: Sets the list of a specific type of subobject.

GetSubObjectIdPrefix: Retrieves the ID prefix for a specific type of subobject.