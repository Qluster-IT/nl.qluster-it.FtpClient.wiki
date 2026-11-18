# Simple (Sys) Log integration

[Home](Home) · [Examples](Examples)

Simple (Sys) Log creates the records and prepares exports. FTP Client can
save an export to a server either through its streamed device action or by
saving a base64 export token.

## Set up and test

1. Make an [FTP write test](Getting-Started) and
   [a first log entry](https://github.com/Qluster-IT/nl.qluster-it.SimpleSysLog/wiki/Getting-Started#add-your-first-log-entry)
   work.
2. For a direct transfer, add FTP Client's device action
   [Save a Simple (Sys) Log export](FTP-Connection-Flow-Actions-Save-Simple-Sys-Log-export).
   Choose CSV, Excel (.xlsx), or JSON, then set the destination folder and
   filename.
3. For a token-based workflow, follow
   [the log-to-FTP walkthrough](https://github.com/Qluster-IT/nl.qluster-it.SimpleSysLog/wiki/Flow-Actions#archive-the-log-to-ftp),
   request a base64 export, then pass its **Log** output directly to
   **Save File from base64**'s **File** field.
4. Match the filename extension to the export format. Run once, download the
   saved file, and verify the test entry before adding a schedule.

[![Flow illustration of a streamed Simple (Sys) Log export with success and error paths](images/syslog-stream-export.svg)](images/syslog-stream-export.svg)

*Flow illustration, not a Homey screen. The direct action streams the export
instead of passing the complete file through a Flow token.*

Do not encode an already-base64 token again. A fixed filename replaces the
previous report; varying names require a retention plan. Logs can contain
private information, so restrict server access. The direct export action
requires both Simple (Sys) Log and Better Logic Library to be running; it
streams the prepared export rather than passing it through a Flow Base64
token. See the FTP Client
[streamed-export example](Examples#save-a-simple-sys-log-export-to-ftp).
