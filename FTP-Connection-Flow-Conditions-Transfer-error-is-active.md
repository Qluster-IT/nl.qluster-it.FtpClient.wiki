# Transfer error is active

[FTP Connection](FTP-Connection) / [Flowcards](FTP-Connection-Flowcards) /
[Conditions](FTP-Connection-Flow-Conditions) / Transfer error is active

## Purpose

Check whether the selected FTP Connection has a latched transfer error. The
condition becomes true after a failed upload or download and remains true
until the alert is cleared.

## Arguments

| Argument | Description |
| --- | --- |
| **Device** | The FTP Connection to check. |

This condition does not check whether the FTP server is currently available.
Use [FTP is ready](FTP-Connection-Flow-Conditions-FTP-is-ready) for that
status, or [Clear transfer error](FTP-Connection-Flow-Actions-Clear-transfer-error)
to reset the alert after investigation.
