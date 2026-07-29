# WebDAV Cloud Backup & Encrypted Restore Guide
## Overview
Knot supports cross-device data synchronization via the WebDAV protocol, with built-in AES256 end-to-end encryption for cloud backups. You can sync, back up and restore notes automatically or manually.

## UI Field Reference (Matching WebDAV Preference Screenshot)
### 1. AES256 Data Encryption Section
Encrypt all backup files uploaded to WebDAV storage. The green toggle is the global switch:
- Enabled: All cloud files are encrypted with AES256. The matching password is required to restore data later.
- Disabled: Cloud files are stored in plain text without encryption protection.

| Input Field | Description |
| ---- | ---- |
| Password | Encryption key stored locally only, never uploaded to cloud storage |
| Confirm | Re-enter the identical encryption password to activate encryption |

### 2. WebDAV Server Connection Config
| Setting | Description |
| ---- | ---- |
| WebDAV URL | Root DAV endpoint provided by your storage service, example: `https://data.cstcloud.cn/dav` |
| Username | Your WebDAV storage account login name |
| Password | Login password for your WebDAV account |

#### Operation Buttons
1. **Select**: Quick fill preset WebDAV service URL templates;
2. **Test**: Verify URL, username and password connectivity. Valid test result saves all current WebDAV settings automatically.

### 3. Auto Sync Toggle
- **Auto Sync**: Active when the green toggle is turned on. Hint text: Data will sync automatically when opening or closing todos and notes pages. Sync only works manually if disabled.

### 4. Manual Action Buttons
1. **Backup**: Manually upload all local note data to your WebDAV cloud storage;
2. **Restore**: Download cloud backup files and overwrite local note database.
The progress bar at the bottom displays real-time upload/download percentage.

## Step-by-Step Configuration
1. Open the WebDAV backup panel via the main menu of Knot;
2. (Optional) Toggle on "Data Encryption (AES256)", set and confirm your encryption password;
3. Fill in WebDAV URL, username and login password, then click "Test" to validate connection;
4. Toggle Auto Sync on or off based on your usage demand;
5. Manual Backup: Click the **Backup** button to upload local data to cloud;
6. Cross-device Restore: Input identical WebDAV credentials and encryption password on new device, click **Restore** to download cloud backups.

## Critical Notes
1. Your encryption password is stored locally only. Lost encryption passwords make encrypted cloud backups unrecoverable — keep it safe.
2. Auto Sync triggers automatically when you open notes, close notes or switch todo lists.
3. Encryption password and WebDAV login credentials are independent: Lost WebDAV password blocks server access; lost encryption password blocks decryption of existing backups.
4. The bottom progress bar shows real-time upload or restore task progress.

## Troubleshooting
1. Connection test failed: Double-check WebDAV URL, username and password, confirm the server is accessible via public network.
2. Restore failed: Ensure your encryption password matches the one used when creating backups.
3. Auto Sync not working: Confirm the Auto Sync toggle is enabled, sync runs when pages are opened or closed.