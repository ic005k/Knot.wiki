# Android All-Files Access Permission Guide

## Why This Permission Is Required
Knot stores all notes as independent Markdown files within an accessible local directory. Enabling **All-files access** brings these critical advantages:
1. **Data security after uninstallation**
If you uninstall Knot, your note files will **not be erased automatically**. Your data remains intact inside the device storage and can be recovered manually via any file manager.
2. **Full access to local attachments**
The app can normally load, embed and preview local image files linked inside notes.
3. **Reliable sync & backup operations**
Cross-device synchronization and local-to-remote full backup functions work without file read/write restrictions.

> Warning: Without this permission, image previews, file attachments and backup workflows may fail unexpectedly.

## General Setup Guidance
Android manufacturers customize system settings, so menu names and paths vary across devices. You can use two universal approaches:
1. Open Knot permission prompt, tap the jump button to enter the system settings page directly.
2. Search for `All files access` / `Manage all files` inside your system Settings search bar (fastest method).

### Brand-specific setting paths
- **Stock Android / LineageOS**
Settings → Apps → See all apps → Knot → Permissions → Files and media → Enable **Allow management of all files**

- **Xiaomi / HyperOS / MIUI**
Settings → Privacy protection → Special permissions → All files access → Toggle on for Knot
Alternative path: Settings → Apps → Manage apps → Knot → Permissions → Storage

- **Huawei / Honor (EMUI / MagicOS)**
Settings → Apps → Special app access → All files access → Enable Knot
Alternative path: Settings → Apps → App management → Knot → Permissions → Storage

- **Samsung One UI**
Settings → Apps → Knot → Permissions → Files and media → **Allow management of all files**
If hidden: Tap the menu icon ⋮ → Special access → All files access

- **OPPO / Realme / OnePlus (ColorOS / OxygenOS)**
Settings → Privacy → Permission manager → Storage → Knot → Allow all file access
Alternative path: Settings → App management → Knot → Permissions

## Common Troubleshooting
- After enabling permission, fully close and restart Knot to apply changes.
- Some system optimization tools may revoke permissions in the background; please add Knot to the whitelist.