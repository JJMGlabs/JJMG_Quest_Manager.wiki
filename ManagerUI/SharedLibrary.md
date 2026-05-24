# SharedLibrary

SharedLibrary is a Razor Class Library that contains all Blazor pages, components, and UI logic shared across the Blazor Server, WPF, and MAUI platforms.

## Service Registration

Each platform host calls `AddSharedLibrary(IConfiguration)` in its startup code. This registers:
- `IQuestDbConnection` as scoped
- `IQuestlineDbConnection` as scoped
- `IQuestlineQuestRelationshipConnection` as scoped
- Writable configuration options for both database connection settings

## IWritableOptions

The Settings page uses `IWritableOptions<T>` to update configuration at runtime. Calling `Update()` reads the current `appsettings.json`, merges the change, and writes it back. The `IOptionsMonitor` in the database connection classes detects the change and clears the cached quest data, so the next read picks up the new path.

## Key Components

**QuestlineNodeTree**: Renders the questline as an SVG graph. Nodes are positioned using a layered BFS layout with radial positioning for levels with more than three quests.

**QuestSubObjectModal**: Base modal for editing measurements, outcomes, and prerequisites. Each sub-object type has a specialised modal that inherits from it.

**DictionaryInput**: Reusable key-value editor for `DeliveryMetadata` and questline `Metadata` fields. Protects reserved keys from deletion.

**DatabaseSettings**: Reusable configuration component used on the Settings page. Validates folder paths and filenames before saving.
