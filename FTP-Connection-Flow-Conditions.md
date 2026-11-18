# FTP Connection conditions

[FTP Connection](FTP-Connection) / [Flowcards](FTP-Connection-Flowcards) /
Conditions

Use these conditions to check the selected FTP Connection device's current
state in a Flow.

| Condition | True when |
| --- | --- |
| [FTP is ready](FTP-Connection-Flow-Conditions-FTP-is-ready) | The most recent status check reports Ready. |
| [Transfer error is active](FTP-Connection-Flow-Conditions-Transfer-error-is-active) | A transfer has failed since the alert was last cleared. |

These conditions check different states. A transfer error does not imply
that FTP is unavailable, and a Ready status does not clear a transfer error.
See the [status and transfer alert guide](FTP-Connection#status-and-transfer-alerts).
