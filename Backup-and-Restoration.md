> **Documentation status:** Based on the v0.4.0 feature documentation on `main` and the published v0.4.1 release. Instructions have not been independently walked through in the installed application. JDCM is alpha software.

# Backup and restoration

Open **Administration → Backup & Restore**. A `.jdcbak` is a complete portable backup of supported local data, including campaigns, reusable content, revisions and managed artwork.

## Create a backup

1. Choose a backup destination on suitable storage, such as local NTFS.
2. Use **Backup Now** and inspect the resulting archive.
3. Copy the backup to independent storage. Do not put your only backup beside your working database.

Backups are unencrypted and subject to ZIP32 size limits. Protect them as you would your campaign files.

## Restore safely

1. Choose the backup and inspect its inventory and integrity results.
2. Review the restoration preview, including conflicts and newer local revisions.
3. Allow JDCM to create the required safety backup before confirming the restore.
4. Review imported records and resolve divergent histories deliberately; restoration is additive, not a blanket replacement.

Restore only trusted archives. Checksums detect corruption, not authenticity.

## Automatic backups

Daily, weekly and on-exit options are independent. Daily is enabled by default; weekly and on-exit are initially disabled. Retention can be set to 1–10 automatic backups (default 3). Manual and pre-restoration backups are excluded from automatic rotation. Scheduling runs only while JDCM is open; on-exit requires normal shutdown.
