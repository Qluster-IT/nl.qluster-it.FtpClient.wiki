# Simple (Sys) Log integration

[Home](Home) · [Examples](Examples)

Simple (Sys) Log prepares a log export; FTP Client can optionally save that
export to a server. FTP Client does not create the log records.

## Set up and test

1. Make an [FTP write test](Getting-Started) and
   [a first log entry](https://github.com/Qluster-IT/nl.qluster-it.SimpleSysLog/wiki/Getting-Started#add-your-first-log-entry)
   work.
2. Follow [the log-to-FTP walkthrough](https://github.com/Qluster-IT/nl.qluster-it.SimpleSysLog/wiki/Flow-Actions#archive-the-log-to-ftp).
3. Request a base64 log export, then pass its **Log** output directly to
   **Save File from base64**'s **File** field.
4. Match the filename extension to the export format. Download the saved file
   and verify the test entry before adding a schedule.

Do not encode an already-base64 token again. A fixed filename replaces the
previous report; varying names require a retention plan. Logs can contain
private information, so restrict server access.
