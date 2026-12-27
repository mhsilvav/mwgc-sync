[Español](CHANGELOG.md) | **English**

# Changelog

All published versions of MWGC-Sync are listed here, from newest to oldest.

## [0.1.0] - 2026-09-28

First test version.

### Added

- Automatic syncing of MyWhoosh activities to Garmin Connect, without duplicates.
- Background watcher: detects a new ride or MyWhoosh closing and uploads the activity on its own.
- Backup copy of every `.fit` file processed.
- System tray icon with the sync status, and Windows notifications.
- Automatic start when signing in to Windows.

### Notes

- Uses unofficial access to Garmin Connect, which may stop working without notice.
- Tested only with MyWhoosh 6.2.0, installed from the Microsoft Store.
