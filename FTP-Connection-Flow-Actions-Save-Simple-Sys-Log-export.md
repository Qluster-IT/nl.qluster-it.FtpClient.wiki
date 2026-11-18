# Save a Simple (Sys) Log export

[FTP Connection](FTP-Connection) / [Flowcards](FTP-Connection-Flowcards) /
[Actions](FTP-Connection-Flow-Actions) / Save a Simple (Sys) Log export

## Purpose

Ask Simple (Sys) Log to prepare an export, then stream it directly to the
selected FTP Connection. This avoids passing the complete export through a
Flow Base64 token.

## Arguments

| Argument | Description |
| --- | --- |
| **Device** | The FTP Connection to receive the export. |
| **Format** | CSV, Excel (`.xlsx`), or JSON. |
| **Directory** | Optional destination folder selected with the FTP picker. |
| **Filename** | Destination filename, optionally including a relative path. Supports [BLL expressions](BLL-Coding). Include an extension matching the selected format. |

The containing folder is created if needed and permitted by the FTP account.
The filename is required. Paths are relative to the device's configured
working-directory root; paths outside it are rejected.

## Requirements and behavior

Simple (Sys) Log and Better Logic Library must be installed and running on
Homey. The action waits for the selected export to be prepared, then streams
the file to FTP. It returns no tokens. If the export cannot be prepared or
the FTP transfer fails, the action reports an error to the Flow.

Saving to an existing filename replaces that file. For scheduled exports,
choose whether to keep one replaceable report or use dated filenames with a
retention plan. Log exports may contain private information; restrict access
to the FTP folder.

## Example

Choose **Excel (.xlsx)**, select `exports` as the **Directory**, and enter
`homey-log.xlsx` as **Filename**. Connect a schedule or manual trigger to the
action and run it once. In Repair, download the file and verify that it opens
as an Excel workbook.

See the [streamed log-export workflow](Examples#save-a-simple-sys-log-export-to-ftp)
and [Simple (Sys) Log integration guide](App-Simple-Sys-Log).
