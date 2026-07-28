Diablo IV Companion — Version 9.1.0.1
Database Repair and Version Comparison Fix

Changes:
- Uses System.Version comparisons for installed and GitHub database versions.
- A newer GitHub version displays the normal update prompt.
- Matching versions display an up-to-date message with an optional reinstall/repair action.
- A local database that fails validation displays a repair-recommended warning.
- Reinstall downloads and validates the same database version before replacing the local copy.
- Existing backup and automatic rollback protections remain enabled.
- An installed database newer than GitHub is not overwritten.


Fix: Normalizes database version numbers so 8.0, 8.0.0, and 8.0.0.0 compare as the same version.
