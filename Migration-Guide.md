# Migration Guide

## Migrating to v6.0.0 (Latest)

Version 6.0.0 introduces a major documentation restructuring and improved web interface usability.

### Key Changes

- **Documentation**: All guides moved to `docs/` with organized subfolders.
- **Web UI**: Added password visibility toggles, better feedback.
- **Structure**: Library folder structure unified.

### Action Items

- Update your local documentation bookmarks.
- Flash the new firmware to get the latest UI improvements.

---

## Migrating to v4.x (RTOS Architecture)

If you are upgrading from v3.x or older, the system has moved to a full FreeRTOS architecture.

### What Changed?

- **Non-Blocking**: Operations like `scan` no longer block the main loop.
- **Tasks**: Logic is split into specialized tasks (`wifi_task`, `tft_task`, etc.).
- **Serial Commands**: Commands are processed asynchronously.

### For Developers

- **`loop()` is empty**: Do not put blocking code in `loop()`.
- **Use Queues**: Send data between tasks using the provided Queue handles.
- **Thread Safety**: Be careful when accessing shared resources (Serial, WiFi) from multiple places; use Mutexes.

### For Users

- **Behavior**: You might notice the LED breathing smoothly even while scanning networks. This is normal and expected (concurrent operation).
- **Commands**: All previous Serial commands (v3.x) remain supported.
