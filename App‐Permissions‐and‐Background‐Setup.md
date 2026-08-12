# App Permissions & Background Setup Guide

## Overview
Knot requires specific system permissions and background privileges to ensure reminders, fitness tracking, voice memo, camera capture and core background functions work reliably.
All permissions are **on-demand requested** and will never be abused.

## Permission Specifications
All access permissions and their usage scenarios are listed below:

| Permission Type | Usage Scenario | Request Timing |
|----------------|----------------|----------------|
| Storage | Local note data storage, Markdown file reading and writing | Auto-requested on first launch |
| Microphone | Voice memo recording function | Triggered when long-pressing the add button on Todo page |
| Camera | Take photos and insert image attachments in notes | Triggered in note editor attachment menu |
| GPS | Outdoor exercise trajectory recording | Activated when using fitness location module |
| Notification | Todo task real-time reminders | Auto-requested on first launch |
| Step Counter | Daily step counting and fitness statistics | Activated when entering fitness module |

## Background Permission Purpose
Enabling background activity and unrestricted battery access ensures core functions work correctly:
- **Real-time Todo Reminders**: Prevent the system from killing the app in standby, avoiding missed task alerts
- **Continuous Exercise Tracking**: Support stable background GPS trajectory recording for running, cycling and other sports
- **Complete Feature Experience**: Guarantee normal cross-app linkage and background service stability

### Potential Issues Without Background Access
- Delayed or completely missing todo reminders
- Interrupted or failed exercise trajectory recording
- Partial functional anomalies due to system background restrictions

## Real-Time Reminder Core Setup
To enable stable reminders, background activity permission is mandatory:
1. Open Android System Settings
2. Enter App Startup Management
3. Allow Knot auto-start and background activities

## Universal Background Configuration Steps
Menu names vary slightly by brand, the general process is as follows:
1. Open **System Settings** → Apps / Application Manager
2. Find **Knot** (quick search recommended)
3. Enable the following items:
   - Auto-start
   - Associated startup
   - Allow background activity
4. Disable battery optimization and power-saving restrictions for Knot

## Brand-Specific Configuration Paths
| Brand | Special Background & Battery Settings |
|-------|----------------------------------------|
| Xiaomi / HyperOS | Security Center → Permissions / Background management |
| Huawei / Honor | Battery → Battery Optimization → Set Knot to unrestricted |
| OPPO / Realme / OnePlus | Battery → High Power Consumption Protection → Allow background running |
| vivo / iQOO | Background Power Management → Allow background activity |
| Samsung One UI | Battery → Background Usage Limits → Remove restrictions |
| Google Pixel (Stock Android) | Apps → Knot → Battery → Unrestricted battery usage |