# How to Use

This guide covers the basic and advanced usage of Decronymer.

## Table of Contents
- [Basic Usage](#basic-usage)
- [Managing Acronym Files](#managing-acronym-files)
- [Tray Icon Menu](#tray-icon-menu)
- [Configuring Settings](#configuring-settings)
- [File Format](#file-format)
- [Advanced Usage](#advanced-usage)

## Basic Usage

### Finding Acronym Definitions

1. Make sure Decronymer is running (look for the icon in your system tray)
2. Copy any text containing an acronym to your clipboard (Ctrl+C or Command+C)
3. If the text matches an acronym in your loaded files, a notification will appear with the meaning
4. The notification will disappear after the configured duration (default is 10 seconds)

For example, if you copy "ASDS" and you're using the included SpaceX.txt file, you'll see a notification showing:
```
ASDS
Autonomous Spaceport Drone Ship - SpaceX's custom-built landing ship.
```

### Adding New Acronyms

To add a new acronym and its definition:

1. Open one of your active acronym files (check the "Active Texts" menu to see which files are currently active)
2. Add a new line using the format: `ACRONYM; Definition and explanation`
   - Note: The default separator is `;` but this can be changed in settings
3. Save the file
4. Right-click the Decronymer tray icon and select "Refresh" to update the database

## Managing Acronym Files

### Activating/Deactivating Files

1. Right-click the Decronymer tray icon
2. Navigate to "Active Texts"
3. Check or uncheck the files you want to activate or deactivate
4. The changes take effect immediately

### Adding New Files

1. Right-click the Decronymer tray icon
2. Navigate to "Active Texts" > "Open Folder"
3. Create a new text file with the appropriate extension (.txt, .csv, or .md)
4. Add your acronyms in the correct format (see [File Format](#file-format))
5. Save the file
6. Right-click the Decronymer tray icon and select "Refresh"
7. The new file will appear in the "Active Texts" menu
8. Check the file to activate it

### Using a Custom Folder

By default, Decronymer uses the "examples" folder included with the application. To use a custom folder:

1. Right-click the Decronymer tray icon and select "Settings"
2. Modify the `folderPath` value in the settings.json file
3. Use an absolute path, e.g., `C:\\Users\\YourName\\Documents\\Acronyms` on Windows or `/Users/YourName/Documents/Acronyms` on macOS/Linux
4. Save the file
5. Right-click the Decronymer tray icon and select "Refresh"

## Tray Icon Menu

The Decronymer tray icon provides access to all functionality:

- **Decronymer vX.X.X**: Shows the application version and opens the website when clicked
- **Active Texts**: Submenu to enable/disable acronym files
  - **File checkboxes**: Toggle active status for each file
  - **Open Folder**: Opens the folder containing acronym files
- **Refresh**: Reloads all settings and acronym files
- **Settings**: Opens the settings.json file for editing
- **Exit**: Closes the application

## Configuring Settings

Decronymer uses a settings.json file for configuration:

1. Right-click the tray icon and select "Settings"
2. Edit the settings file in your default text editor
3. Save the file
4. Refresh Decronymer to apply the changes

### Available Settings

| Setting | Description | Default Value |
|---------|-------------|---------------|
| `folderPath` | Path to folder containing acronym files | `"examples"` |
| `extensions` | File extensions to recognize | `["txt", "csv", "md"]` |
| `separator` | Character between acronym and definition | `";"` |
| `muteNotifications` | Whether notifications play a sound | `true` |
| `notificationDuration_ms` | How long notifications display (milliseconds) | `10000` |
| `showInActionCenter` | Keep notifications in action center | `false` |
| `clipboardTimer_ms` | How often to check clipboard (milliseconds) | `500` |
| `maxAcronymChars` | Maximum length to consider as an acronym | `15` |
| `urgency` | Notification priority level | `"normal"` |
| `activeFiles` | Dictionary of files and their active status | `{"SpaceX.txt": true}` |

> ⚠️ Warning: If invalid settings are saved, Decronymer will reset to default settings!

## File Format

Acronym files must follow a specific format:

```
ACRONYM; Definition and explanation
ACS; Attitude Control System - Synonymous with Reaction Control System
```

- Each acronym must be on a new line
- The acronym comes first, followed by the separator character (default `;`)
- After the separator, write the definition and explanation
- Files can be organized however you like (alphabetically, by category, etc.)
- Empty lines are ignored
- Lines without the separator are ignored

## Advanced Usage

### Team Sharing

To share acronyms with a team:

1. Set up a shared folder (e.g., in Google Drive, Dropbox, or a network share)
2. Update the `folderPath` in settings.json to point to this shared location
3. Team members can all point their Decronymer installations to the same folder
4. Changes made by one team member will be available to all after refreshing

### Multiple Topic-Specific Files

You can organize acronyms into multiple files by topic:

- `medical.txt` for medical terms
- `programming.txt` for programming terms
- `project-x.txt` for specific project terms

Enable only the files relevant to your current task to avoid notification overload.

### Using with Documentation

When writing documentation:

1. Create an acronym file specifically for your documentation project
2. Add all acronyms used in the documentation
3. Enable this file in Decronymer
4. As you read or edit the documentation, you can quickly check acronym meanings
