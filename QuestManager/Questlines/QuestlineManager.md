# QuestlineManager

The QuestlineManager navigates the questline graph using the player's current progression data. It wraps the `QuestProgressionManagerClient` and traverses quest outcomes to determine position within a questline.

All navigation methods are available in two overloads: one accepts a `Quest` object, the other accepts a quest ID string.

### Methods
GetQuestline: Returns the full questline as a list of paths. Each inner list is one possible sequence of quests from start to end.

GetNextQuestInQuestline: Returns the quests that follow the given quest in the questline. Returns multiple quests if the questline branches at this point.

GetPreviousQuestInQuestline: Returns the quests that precede the given quest in the questline. Pass `hasBeenCompleted` to filter by completion state.

GetRemainingQuestsInQuestline: Returns all quest paths that have not yet been followed from the given quest's position onward.

GetPreviousQuestsInQuestline: Returns all quest paths that precede the given quest's position.
