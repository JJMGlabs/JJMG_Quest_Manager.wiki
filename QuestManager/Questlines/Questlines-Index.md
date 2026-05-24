# Questlines

A questline is an ordered sequence of quests where completing one quest leads to the next. Questlines are defined entirely through quest outcomes — no separate questline graph structure is required.

## How Questlines Work

Questline membership is defined by adding a `questLineId` key to an outcome's `DeliveryMetadata`. When the QuestlineManager reads quests, it traverses their outcomes to build the questline graph. Quests with no incoming questline outcomes are treated as the starting points; quests referenced in those outcomes follow in sequence.

This means:
- Prerequisites control when a quest becomes available to a player
- Outcomes control the questline structure and what comes next

## Libraries

[QuestlineMetadata](https://github.com/JJMGlabs/JJMG_Quest_Manager/wiki/QuestlineMetadata): Stores the name and description of a questline.

[QuestlineDbConnection](https://github.com/JJMGlabs/JJMG_Quest_Manager/wiki/QuestlineDbConnection): Reads and writes questline metadata to the database.

[QuestlineManager](https://github.com/JJMGlabs/JJMG_Quest_Manager/wiki/QuestlineManager): Navigates the questline graph using player progression data.
