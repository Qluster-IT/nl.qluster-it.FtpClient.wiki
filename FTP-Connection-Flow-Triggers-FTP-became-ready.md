# FTP became ready

[FTP Connection](FTP-Connection) / [Flowcards](FTP-Connection-Flowcards) /
[Triggers](FTP-Connection-Flow-Triggers) / FTP became ready

## Purpose

Start a Flow when the selected FTP Connection changes to **Ready** after a
successful status check. Use it to notify that a connection has recovered or
to resume work that depends on the server.

## Arguments

| Argument | Description |
| --- | --- |
| **Device** | The FTP Connection to monitor. |

This trigger provides no tokens. It runs on a transition to Ready, not on
every successful check. Status checks run at startup and at the configured
interval.

See [monitor FTP availability](Examples#monitor-ftp-availability) or the
[trigger index](FTP-Connection-Flow-Triggers).
