Measurements are used to measure quest progression, each quest needs at least one measurement otherwise a quest will reach an outcome immediately. 

#### Properties
MeasurementReached: Indicates whether the measurement has reached the desired progress.

MeasurementFailed: Indicates whether the measurement has failed.

QuestCompletionRequirement: Indicates whether the measurement is a requirement for quest completion.

TriggeredGameEventIDs: List of game event IDs triggered upon reaching the measurement.
Methods

### Methods

Measure(progressValue): Evaluates the progress value against the target and sets the MeasurementReached property accordingly.

SetForRepeat(): Prepares the measurement for repetition by resetting MeasurementReached and MeasurementFailed properties.