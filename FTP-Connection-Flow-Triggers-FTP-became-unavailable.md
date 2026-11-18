# FTP became unavailable

[FTP Connection](FTP-Connection) / [Flowcards](FTP-Connection-Flowcards) /
[Triggers](FTP-Connection-Flow-Triggers) / FTP became unavailable

## Purpose

Start a Flow when the selected FTP Connection becomes **Unavailable**. A
status check tests whether Homey can connect and list the configured root.
The trigger runs after two consecutive checks fail, not after just one
transient failure.

## Arguments

| Argument | Description |
| --- | --- |
| **Device** | The FTP Connection to monitor. |

This trigger provides no tokens. Checks run at startup and at the configured
interval (five minutes by default); after the first failure, FTP Client retries
after 15 seconds.

See [monitor FTP availability](Examples#monitor-ftp-availability) or the
[trigger index](FTP-Connection-Flow-Triggers).
