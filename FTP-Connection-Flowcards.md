# FTP Connection Flowcards

[Devices](Devices) / [FTP Connection](FTP-Connection) / Flowcards

Use these device cards to monitor an FTP server and work with its files. The
device checks availability in the background; a Flow can also check it on
demand, react to connection changes, or handle individual failed transfers.

- [Triggers](FTP-Connection-Flow-Triggers) — react when the server becomes
  ready or unavailable, or when an upload or download fails.
- [Conditions](FTP-Connection-Flow-Conditions) — check current readiness or
  whether a transfer-error alert is latched.
- [Actions](FTP-Connection-Flow-Actions) — check or clear device status, list
  files, retrieve URLs and images, upload data, or save a log export.
- [Examples](Examples) - complete workflows using these cards.
- [BLL coding](BLL-Coding) - dynamic filenames in supported fields.

Choose the FTP Connection device for the server each card should use. File
pickers start at that device's configured root, and paths outside it are
rejected. Connect actions in order so an upload finishes before the next
action opens the same file.

For the app-level HTTP/HTTPS image action, see the [main Flows index](Flows).
