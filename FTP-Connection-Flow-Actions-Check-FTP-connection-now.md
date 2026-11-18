# Check FTP connection now

[FTP Connection](FTP-Connection) / [Flowcards](FTP-Connection-Flowcards) /
[Actions](FTP-Connection-Flow-Actions) / Check FTP connection now

## Purpose

Immediately check whether Homey can connect to the selected server and list
the device's configured root. This is useful when a Flow needs a fresh result
instead of the last scheduled status.

## Arguments

| Argument | Description |
| --- | --- |
| **Device** | The FTP Connection to check. |

The action returns no tokens. It completes successfully when the check
succeeds. If the check fails, the action reports an error to the Flow and the
device status follows its normal retry behavior.

See [FTP is ready](FTP-Connection-Flow-Conditions-FTP-is-ready) for checking
the last known status without starting a new check.
