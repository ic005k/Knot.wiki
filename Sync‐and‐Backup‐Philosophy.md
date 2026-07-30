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

### Architectural Trade-offs in Mainstream Solutions

While cloud-primary and database-centric architectures have successfully optimized for real-time collaboration and server-side search, they introduce inherent structural trade-offs that Knot intentionally avoids:

- **Data Ownership vs. Service Dependency:** Cloud-primary models treat remote storage as the authoritative source, reducing local content to a transient cache. While this maximizes cross-device accessibility, it creates a single point of dependency: long-term data retention becomes contingent on service continuity, account status, and provider policies, rather than user-controlled local files.
- **Query Performance vs. Format Portability:** Encapsulating notes within proprietary databases optimizes structured queries and relational linking. However, this couples data readability directly to the application’s runtime and export tooling. Unlike standalone Markdown files, database-encapsulated notes cannot be reliably browsed, migrated, or recovered using standard filesystem tools if the application becomes unavailable or the database corrupts.
- **Sync Convenience vs. Backup Clarity:** Many integrated synchronization solutions conflate transit state with persistent backup within the same storage namespace. This obscures the operational boundary between disposable sync artifacts and authoritative archives, making it difficult for users to safely manage storage hygiene without inadvertently risking irreversible data loss.

## Benefits of Knot’s Architecture
1. **Local-first data ownership**
Local files remain the source of truth. Synchronization transit data is disposable, removing dangerous reliance on remote servers.
2. **Highly resilient note storage**
Standalone Markdown files avoid single points of failure caused by database damage. Notes can be browsed, copied and migrated with standard file tools, independent of Knot.
3. **Strict separation of sync and backup**
Transient sync data and permanent full backups occupy separate remote storage paths. Users may clear synchronization transit data freely without affecting secure full archives.
4. **Distinct operational boundaries**
Cross-device real-time synchronization and complete disaster recovery are separated workflows. Users can clearly differentiate between "keeping multiple devices consistent" and "long-term secure data archiving".