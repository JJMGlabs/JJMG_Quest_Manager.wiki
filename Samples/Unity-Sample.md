# Unity Sample

The Unity 2D sample demonstrates how to embed the Quest Manager libraries directly into a Unity project. It uses the core quest and questline libraries without any UI shared with the Manager UI — the Unity UIElements/UIToolkit framework is used for all interface rendering.

The sample is located at `Samples/Unity/JJMG Quest Manager Unity 2D`.

## Configuration

Database paths are stored as JSON in `Application.persistentDataPath/Configuration/JournalSettings.json`. The Settings page in the sample reads and writes this file. The format mirrors the Manager UI `appsettings.json` structure:

```json
[
  {
    "SectionName": "QuestDb",
    "FolderPath": "...",
    "FileName": "...",
    "Delimiter": ""
  },
  {
    "SectionName": "QuestlineDb",
    "FolderPath": "...",
    "FileName": "...",
    "Delimiter": ""
  }
]
```

## Key Scripts

**DbBindingManager**: The main MonoBehaviour. Loads settings, initialises `QuestProgressionManagerClient` and `QuestlineManager`, and binds the resulting data to UIElements ListViews.

**SettingsManager**: Static utility that reads and writes the settings JSON file. Used by both `DbBindingManager` and `SettingsPageController`.

**SettingsPageController**: Manages the settings UI panel. Validates folder paths and filenames, and persists changes via `SettingsManager`.

**DatabaseSettings**: MonoBehaviour that handles validation logic for a single database settings entry (folder path and filename).

## Data Flow

1. `SettingsManager.Load()` reads `JournalSettings.json`
2. `DbBindingManager` passes the loaded paths to `QuestProgressionManagerClient`
3. `QuestProgressionManagerClient.Start()` merges the database quests with any saved player progression
4. Quest and questline data is bound to UIElements ListViews for display
5. Settings changes are validated in `SettingsPageController` and saved via `SettingsManager.Save()`
