Outcomes are activated when all associated measurements or external game events are satisfied. An outcome can be read by the application to produce any effect.

Questline membership is defined through outcomes, not prerequisites. An outcome that carries a `questLineId` in its `DeliveryMetadata` marks the quest that follows in the questline.

#### Properties
MeasurementDependancyIds: List of measurement IDs that must be reached for this outcome to activate.

GameEventDependancyIds: List of game event IDs that must occur for this outcome to activate.

DeliveryMetadata: Key-value metadata used to handle delivery of the outcome in the application.

Accepted: Indicates whether the outcome has been accepted by the application. Accepted outcomes are not returned again.

RepeatOutcome: Indicates whether the outcome resets for a new run when the quest repeats.

#### Reserved DeliveryMetadata Keys
`QuestO`: Stores the ID of a quest that this outcome delivers. Used to link one quest as a direct result of another.

`questLineId`: Stores the ID of the questline this outcome belongs to. Outcomes carrying this key are what define the graph edges of a questline.

#### Methods
isQuestlineOutcome: Returns true if this outcome carries a `questLineId` in its DeliveryMetadata.

GetQuestlineId: Returns the questline ID from DeliveryMetadata, or null if not set.

GetQuestIdFromOutcome: Returns the quest ID from DeliveryMetadata, or an empty string if not set.
