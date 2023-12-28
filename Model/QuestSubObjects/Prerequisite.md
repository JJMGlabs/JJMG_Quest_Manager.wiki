Prerequisites are conditions that need to be met for a quest to become available to a user. This might include other quests which effectively can be used to create questlines.

#### Properties
isPrerequisiteMet: Indicates whether the prerequisite has been met.

isPrerequisiteCancelled: Indicates whether the prerequisite has been cancelled and should not affect player progression.

RevealsQuest: Indicates whether the quest is revealed to a player when this prerequisite is met.

Metadata: Metadata to store additional information about the prerequisite, such as targeting the completion of a quest.

### Methods
UpdatePrerequisite(string prerequisiteMetadataUpdate): Updates the prerequisite based on metadata changes.

UpdatePrerequisite(bool prerequisiteMet): Updates the prerequisite based on a Boolean value.

CancelPrerequisite(bool cancelPrerequisite): Cancels the prerequisite, preventing it from affecting player progression.