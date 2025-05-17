# Troubleshooting

This guide covers common issues and solutions when using Decronymer.

## Table of Contents
- [General Troubleshooting](#general-troubleshooting)
- [Notification Issues](#notification-issues)
- [Clipboard Detection Issues](#clipboard-detection-issues)
- [File Loading Issues](#file-loading-issues)
- [Settings Problems](#settings-problems)
- [Platform-Specific Issues](#platform-specific-issues)
- [Reporting Bugs](#reporting-bugs)

## General Troubleshooting

### Decronymer Not Starting

If Decronymer doesn't start:

1. Check if the application is already running in the system tray
2. Try running as administrator (Windows) or with sudo (Linux)
3. Check system logs for errors
4. Ensure you have the correct version for your operating system

## Notification Issues

### No Notifications Appearing

If acronyms are not triggering notifications:

1. Make sure you have at least one file activated in the "Active Texts" menu
2. Make sure the acronym is not bigger than `maxAcronymChars` (default: 15)
3. Ensure the acronym is copied exactly (case-sensitive)
3. Check that the copied text exactly matches an acronym in your files
4. Verify your system allows notifications from Decronymer
5. Check if OS is not in focus mode due to e.g. MS teams
6. Some applications use special clipboard formats - try copying from a plain text editor

### System Notification Settings

Ensure your operating system is configured to show Decronymer notifications:

**Windows 10/11:**
1. Go to Settings > System > Notifications
2. Make sure notifications are enabled
3. Find Decronymer in the list and ensure it's allowed

**macOS:**
1. Go to System Preferences > Notifications
2. Find Decronymer and ensure notifications are enabled
3. Choose the notification style (banners or alerts)

**Linux:**
This varies by distribution, but generally:
1. Check system settings or notification daemon settings
2. Ensure desktop notifications are enabled

## Clipboard Detection Issues

### Acronyms Not Being Detected

### Performance Issues

If Decronymer is causing performance problems:

1. Increase the `clipboardTimer_ms` value in settings.json (higher values mean less frequent checks)
2. Reduce the number of active acronym files
3. Split large acronym files into smaller ones
4. Activate only the files you need for your current task

## File Loading Issues

### Files Not Appearing in Menu

If your acronym files don't appear in the "Active Texts" menu:

1. Verify the files have the correct extension (.txt, .csv, or .md)
2. Check that the files are in the correct folder (specified by `folderPath` in settings)
3. Use "Open Folder" to confirm the correct location
4. Try the "Refresh" option in the tray menu
5. Ensure file permissions allow Decronymer to read the files

### Incorrect Definitions

If acronyms are detected but show incorrect definitions:

1. Check your file format (acronym first, then separator, then definition)
2. Verify the separator in your files matches the `separator` in settings.json
3. Look for duplicate acronyms across different files (the last loaded one takes precedence)

## Settings Problems

### Settings Not Saving

If changes to settings don't persist:

1. Make sure you're editing the correct settings.json file
2. Ensure the JSON format is valid (no missing commas, quotes, or brackets)
3. Check file permissions to ensure Decronymer can write to the settings file
4. Try running the application with administrator/sudo privileges

### Settings Reset to Default

If settings reset to default values:

1. This happens when the settings.json file contains invalid JSON
2. Use a JSON validator to check your settings file
3. Make changes one at a time and refresh to identify problematic settings
4. Backup your settings file before making changes

## Platform-Specific Issues

### Windows Issues

**Notifications Not Working:**
1. Check the Focus Assist settings (may block notifications)
2. Verify Windows notification settings for Decronymer
3. Try setting `urgency` to "critical" in settings.json

**Application Missing from Tray:**
1. Check the hidden icons area (click the up arrow in the system tray)
2. Restart Windows Explorer

### macOS Issues

**Permissions Issues:**
1. Go to System Preferences > Security & Privacy > Privacy
2. Ensure Decronymer has permissions for Accessibility and Input Monitoring

**Notifications Not Working:**
1. Check Focus/Do Not Disturb settings
2. Verify notification permissions in System Preferences

### Linux Issues

**Notifications Not Working:**
1. Ensure a notification daemon is running (like dunst, notify-osd)
2. Check desktop environment notification settings

**Tray Icon Not Visible:**
1. Some desktop environments require additional packages for tray icons
2. Try installing `libappindicator` for your distribution

## Reporting Bugs

If you encounter an issue not covered here:

1. Check the [GitHub Issues](https://github.com/rFarinha/Decronymer/issues) to see if it's already reported
2. Create a new issue with:
   - Detailed description of the problem
   - Steps to reproduce
   - Your operating system and Decronymer version
   - Screenshots if applicable
   - Any error messages or logs

For urgent assistance, consider [supporting the project](https://ko-fi.com/M4M71EIAS9) and contacting the developer directly.
