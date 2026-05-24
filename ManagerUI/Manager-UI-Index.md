# Manager UI

The Manager UI is a developer tool for creating and managing quests. It is available on three platforms from a single shared codebase:

- **Blazor Server** — runs as a web application
- **WPF** — runs as a Windows desktop application
- **MAUI** — runs as a cross-platform desktop or mobile application (Windows, Android, iOS, macOS)

All three platforms share the same Blazor component library ([SharedLibrary](https://github.com/JJMGlabs/JJMG_Quest_Manager/wiki/SharedLibrary)). Each platform host is minimal — it configures services and loads the shared components into its native container.

## Backend Access

The UI accesses the Quest Manager libraries directly via assembly reference. There is no HTTP layer between the UI and the core quest logic.

## Configuration

Each platform reads its database paths from `appsettings.json`:

```json
{
  "QuestDb": {
    "BasePath": "",
    "DbName": "\\JJMGquestManager",
    "CollectionName": "\\questDb.json"
  },
  "QuestlineDb": {
    "BasePath": "",
    "DbName": "\\JJMGquestManager",
    "CollectionName": "\\questlineDb.json"
  }
}
```

Settings can be changed at runtime from the Settings page in the UI. Changes are written back to `appsettings.json` and take effect immediately without restarting.

## Pages

**Manage Quests (`/`)**: Lists all quests with add, edit, and delete actions.

**QuestLines (`/questLines`)**: Lists questlines with add, edit, and delete actions. Includes a node graph view of the questline structure.

**Settings (`/settings`)**: Configure the database file paths for both the quest and questline databases.
