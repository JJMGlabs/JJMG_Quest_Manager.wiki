# Quest

Quests are the central entity in the quest manager. Each quest is independent and managed based on its state, priority, visibility, and tracking. Quests are grouped into questlines by linking their outcomes — see the [Questlines Index](https://github.com/JJMGlabs/JJMG_Quest_Manager/wiki/Questlines-Index).

### Properties
Id: Unique identifier for the quest, used internally by the Quest Manager.

Name: Name of the quest as it appears to users.

Description: Description of the quest as it might appear in the app's UI.

State: Current state of the quest (e.g., Active, Complete, Failed). Typically used to organise a quest's visibility or location in the app's UI.

QuestPriority: Classifies the quest by importance for use in the app's UI.

PlayerVisible: Indicates whether the quest is visible in the UI.

Tracked: Indicates if a player is actively tracking progression for this quest.

Repeatable: Indicates if this quest can be repeated.

QuestPrerequisites: List of prerequisites that must be met for the quest to become available.

QuestMeasurements: List of measurements that track quest progress. All measurements marked as completion requirements must be reached for the quest to complete.

QuestOutcomes: List of outcomes delivered when the quest completes.

repeats: Record of all previous completed runs of this quest when Repeatable is true. Each entry is a full copy of the quest at the time it was repeated, including its outcomes.

### Methods

OverwriteData: Overwrites quest data with the provided data while keeping the same ID.

SetQuestSubObjectIds: Assigns unique identifiers to all SubObjects in the quest.

BeginRepeat: Saves the current quest state to repeats, resets measurements, and sets the quest back to current for a new run.

GetRepeatData: Retrieves all previous run records for this quest.

AcceptQuestOutcomes: Marks all outcomes on a completed quest as accepted and returns them. Accepted outcomes are not returned again.

OverwriteNonClientModifiedData: Applies updated quest data from the database while preserving player-side progression on unchanged SubObjects.

OverwriteSubObjectList: Replaces the list of a specific SubObject type (measurements, outcomes, or prerequisites).

AddSubObject: Adds a SubObject of type measurement, outcome, or prerequisite to the quest.

FindAndReplaceSubObject: Finds a SubObject by ID and replaces it.

RemoveSubObject: Removes a SubObject from the quest by ID.

GetSubObjectList: Retrieves the list of a specific SubObject type.

SetSubObjectList: Sets the list of a specific SubObject type.

GetSubObjectIdPrefix: Retrieves the ID prefix used for a given SubObject type.
