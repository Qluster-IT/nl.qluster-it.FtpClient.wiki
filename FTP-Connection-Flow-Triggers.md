# FTP Connection triggers

[FTP Connection](FTP-Connection) / [Flowcards](FTP-Connection-Flowcards) /
Triggers

These device triggers start a Flow when FTP status changes or a file transfer
fails. Select the FTP Connection device you want to monitor.

| Trigger | When it runs |
| --- | --- |
| [FTP became ready](FTP-Connection-Flow-Triggers-FTP-became-ready) | The device changes from another state to Ready after a successful check. |
| [FTP became unavailable](FTP-Connection-Flow-Triggers-FTP-became-unavailable) | Two consecutive checks fail to connect and list the configured root. |
| [A transfer failed](FTP-Connection-Flow-Triggers-A-transfer-failed) | An FTP upload or download fails; provides operation, relative path, and reason tokens. |

FTP status is checked at startup and at the configured interval. The default
interval is five minutes; after the first failed check, a retry runs after
15 seconds. The failure trigger runs for each failed operation, even if the
transfer-error alert is already active.

See [monitor FTP availability](Examples#monitor-ftp-availability) for a
workflow, or return to the [Flowcard overview](FTP-Connection-Flowcards).
