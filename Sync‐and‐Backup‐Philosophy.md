# Sync & Backup Philosophy

## Core Design Concept
Knot fully decouples real-time note synchronization and full data backup into two independent remote storage channels.
Remote storage functions only as a temporary transit hub for synchronization, rather than the authoritative storage of user data.

1. **Synchronization Transit Channel**
The remote location only transfers incremental note changes to keep all connected clients synchronized.
All transit files on the remote side can be deleted safely at any time. Removing these files will only break ongoing cross-device synchronization, and **will not destroy any local note data**. All notes are stored locally as the primary data source.

2. **Full Backup Channel**
When users require permanent remote archiving of all local content, Knot provides a dedicated full backup entry (the upload button on the main interface).
This feature compresses the complete local dataset and uploads the archive to a separate remote storage location, fully isolated from synchronization transit storage.
Users can restore the entire Knot dataset from this archive via the restore button in the cloud backup and recovery panel.

## Native Note Storage Architecture
Every note is stored as an independent Markdown file with minimal granularity.
Raw note content is never stored inside a database.

## Common Industry Pain Points
Most mainstream note applications suffer from these structural drawbacks:
- Cloud storage is treated as primary storage, while local content works only as a cache. Loss or corruption of cloud data may lead to irreversible data loss.
- Notes are encapsulated within databases. Database corruption, version conflicts or program crashes can make all notes unreadable.
- Synchronization and backup share the same storage space. Users cannot clean up synchronization intermediate data without risking permanent data loss.

## Benefits of Knot’s Architecture
1. **Local-first data ownership**
Local files remain the source of truth. Synchronization transit data is disposable, removing dangerous reliance on remote servers.
2. **Highly resilient note storage**
Standalone Markdown files avoid single points of failure caused by database damage. Notes can be browsed, copied and migrated with standard file tools, independent of Knot.
3. **Strict separation of sync and backup**
Transient sync data and permanent full backups occupy separate remote storage paths. Users may clear synchronization transit data freely without affecting secure full archives.
4. **Distinct operational boundaries**
Cross-device real-time synchronization and complete disaster recovery are separated workflows. Users can clearly differentiate between "keeping multiple devices consistent" and "long-term secure data archiving".