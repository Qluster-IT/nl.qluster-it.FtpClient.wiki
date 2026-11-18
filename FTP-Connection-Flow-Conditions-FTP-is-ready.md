# FTP is ready

[FTP Connection](FTP-Connection) / [Flowcards](FTP-Connection-Flowcards) /
[Conditions](FTP-Connection-Flow-Conditions) / FTP is ready

## Purpose

Check whether the selected FTP Connection's most recent status check reported
**Ready**. This condition reads the device status; it does not initiate a new
connection check.

## Arguments

| Argument | Description |
| --- | --- |
| **Device** | The FTP Connection to check. |

Use [Check FTP connection now](FTP-Connection-Flow-Actions-Check-FTP-connection-now)
when the Flow must initiate an immediate check. A transfer error is tracked
separately; see [Transfer error is active](FTP-Connection-Flow-Conditions-Transfer-error-is-active).
