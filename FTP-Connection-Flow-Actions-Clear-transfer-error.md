# Clear transfer error

[FTP Connection](FTP-Connection) / [Flowcards](FTP-Connection-Flowcards) /
[Actions](FTP-Connection-Flow-Actions) / Clear transfer error

## Purpose

Reset the selected FTP Connection's latched **Transfer error** capability to
**No** after you have investigated the failed transfer.

## Arguments

| Argument | Description |
| --- | --- |
| **Device** | The FTP Connection whose alert should be cleared. |

The action returns no tokens and does not retry the transfer or check FTP
availability. A later failed upload or download sets the alert again.

See [A transfer failed](FTP-Connection-Flow-Triggers-A-transfer-failed) and
[Transfer error is active](FTP-Connection-Flow-Conditions-Transfer-error-is-active).
