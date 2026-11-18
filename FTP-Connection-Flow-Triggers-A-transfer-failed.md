# A transfer failed

[FTP Connection](FTP-Connection) / [Flowcards](FTP-Connection-Flowcards) /
[Triggers](FTP-Connection-Flow-Triggers) / A transfer failed

## Purpose

Start a Flow after an FTP upload or download fails. Use its tokens to identify
the operation in a notification or log. The trigger runs for every failed
transfer, including when the device's **Transfer error** alert is already Yes.

## Arguments

| Argument | Description |
| --- | --- |
| **Device** | The FTP Connection used for the transfer. |

## Tokens

| Token | Type | Description |
| --- | --- | --- |
| **Operation** | Text | The type of attempted transfer. |
| **File path** | Text | Path relative to the device's configured root. |
| **Reason** | Text | A short safe reason; may include a recognized FTP or network error code. |

Rejected or unsafe paths are not copied into the path token. The alert remains
active until cleared separately. Keep notifications private if they contain
filenames or other operational details.

See [monitor FTP availability](Examples#monitor-ftp-availability).
