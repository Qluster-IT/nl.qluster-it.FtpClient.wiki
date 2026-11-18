# Examples

[Home](Home) / Examples

Choose the example that matches what you'd like to do. Start with the small
test, check the result, and then adapt it to your own files or devices.
The [text-file example](#first-test-without-a-script) is a useful first Flow.

These workflows build on examples discussed in the
[FTP Client community topic](https://community.homey.app/t/70876), with details
checked against the current app. Other apps supply the triggers and consuming
actions that use the file or image; their exact card names can vary.

Tap any diagram to open the full-size image for zooming on a phone.

**On this page**

- [Before you start](#before-you-start)
- [Camera snapshots](#save-a-camera-snapshot-to-a-nas)
- [Audio playback](#play-an-audio-file-on-a-speaker)
- [Text and HTML files](#save-text-or-html-as-a-file)
- [App exports](#export-a-file-supplied-by-another-app)
- [Copy a file from a URL](#copy-a-file-from-a-url)
- [Simple (Sys) Log export](#save-a-simple-sys-log-export-to-ftp)
- [FTP monitoring](#monitor-ftp-availability)
- [Working directory](#keep-file-operations-inside-a-working-directory)
- [HTTP images](#retrieve-an-image-from-an-http-url)
- [Several FTP images](#process-several-ftp-images)
- [Errors and execution order](#handle-errors-and-execution-order)
- [Next steps](#next-steps)

<a id="before-trying-a-recipe"></a>

## Before you start

For examples using FTP, first complete the
[small-file transfer check](Getting-Started#verify-your-first-file-transfer).
Use a writable test folder and sample files that you can safely replace.

> [!WARNING]
> Saving to an existing filename replaces that file. Use unused test names
> before trying an upload example on important data.

- Replace server, folder, camera, and speaker selections with your own.
- Names such as `doorbell-test.jpg`, `track.mp3`, and `temperature.txt` are
  examples. Use an extension matching the actual bytes; FTP Client does not
  convert formats by changing a filename.
- Connect cards in execution order. In Advanced Flow, select output tokens
  from the preceding card, not a similarly named token from another branch.
- Check the expected result after each step before adding schedules or loops.

## Copy a file from a URL

When another app or server supplies a direct download URL, use
[Save file from URL](FTP-Connection-Flow-Actions-Save-file-from-URL).
Select a writable test Path, enter an unused destination filename, and
connect the source URL token to **URL**. Save the Flow, then run it and
compare the saved file with the source.

![Illustration showing a direct file URL copied to a selected FTP path and checked after upload](images/save-file-from-url.svg)

*Connection illustration: pass the URL, not the file contents, between
cards. For log archives, prefer the dedicated
[Simple (Sys) Log export card](FTP-Connection-Flow-Actions-Save-Simple-Sys-Log-export).*

## Save a camera snapshot to a NAS

A **NAS** is a network storage device. In this example, you'll save a picture
from your camera to a folder on it.

**Requires:** a working FTP Connection and a camera app that supplies an
Image token. This example assumes a JPEG snapshot; adapt the extension if
your camera returns another format.

1. Add an FTP Connection for the NAS and verify that you can upload a file from
   its repair view.
2. Start a Flow from a doorbell event or another camera-related trigger.
3. Obtain an **Image** token from the camera app.
4. Add FTP Client's **Save Image Token** action and supply that Image token.
5. Select a writable test folder and enter `doorbell-test.jpg` as the filename.
6. Run the Flow, refresh the FTP folder in **Repair**, and download the file.

[![Flow illustration connecting a camera event's Image token to Save Image Token and an FTP file](images/camera-snapshot-to-ftp.svg)](images/camera-snapshot-to-ftp.svg)

*Flow illustration, not a Homey screen. Connect the camera's Image token to
**Save Image Token**.*

| Source | Connect to |
| --- | --- |
| Camera action's **Image** token | **Save Image Token**: image-token input |

```mermaid
flowchart TD
  Event["Doorbell or test trigger"] --> Snapshot["Get camera Image token"]
  Snapshot -->|"Image token"| Save["FTP Client: Save Image Token"]
  Save -->|"success"| Check["Check saved image"]
  Save -->|"error"| Report["Report failure"]
```

*Connection diagram for Advanced Flow, not a screenshot. Choose the snapshot
and notification/logging cards provided by your installed apps. Use the
diagram's zoom controls on small screens; the steps and token mapping above
also describe the connections in text.*

**Expected result:** the selected folder contains `doorbell-test.jpg`, and
opening it shows the snapshot supplied to the Flow.

The filename is your chosen destination name, not automatically the camera
token's name. Include an appropriate file extension. Reusing a fixed name
replaces the existing file rather than keeping a snapshot history.

To show the saved image later, use **Get an Image Token** with that same
directory and filename, then pass its Image output to an action that accepts
image tokens. If you need precisely the same snapshot in several actions,
reuse the original Image token rather than asking the camera for new snapshots.

### Keep successive snapshots

After the fixed-name test works, use a varying filename such as
`doorbell-{[ Date.now() ]}.jpg`. This preserves separate runs unless they
produce the same timestamp. If another card must retrieve that exact saved
file, calculate the filename once and reuse its value; evaluating the
timestamp again selects a different name.

A fixed name keeps one current image; varying names build an archive and
need a plan for deleting old files on the server. Avoid storing camera images longer than
needed, and restrict access to the archive.

[![Illustration comparing a fixed snapshot filename with timestamped files and their retention needs](images/camera-snapshot-retention.svg)](images/camera-snapshot-retention.svg)

*Filename illustration: a fixed name replaces one file; varying names need
an archive-retention plan.*

See the [snapshot-saving discussion](https://community.homey.app/t/70876/93)
and [BLL coding](BLL-Coding).

## Play an audio file on a speaker

**Requires:** a working FTP Connection, a small audio file that your speaker
supports, and a speaker action accepting an audio URL. Use a test file such
as `track.mp3`; renaming another format to `.mp3` does not convert it.

1. Upload a playable audio file to your FTP server, using the repair view.
2. Add **Get file URL**, select the FTP Connection and the audio file.
3. Connect its output to your speaker app's action that accepts an audio URL.
4. Use **URL** or **Cloud URL**, depending on which address the speaker can reach.

[![Flow illustration connecting an FTP audio file through Get file URL to a speaker address field](images/audio-playback.svg)](images/audio-playback.svg)

*Flow illustration, not a Homey screen. Generate the URL immediately before
the speaker action.*

| Source | Connect to |
| --- | --- |
| **Get file URL**: **URL** or **Cloud URL** | Speaker action: its audio-address field |

**Expected result:** the speaker plays the selected audio file after the URL
action succeeds. If the URL can be opened by your phone but not the speaker,
check the speaker's own reachability and format support rather than assuming
the FTP download failed.

The speaker must support the audio format and the returned URL. The community
topic demonstrates Sonos playback; that does not guarantee every player accepts
the same URL. Generate the URL just before playback rather than storing a
temporary link for later use.

Saving a base64 audio file works too: run **Save File from base64** first,
then **Get file URL** after the upload completes. The save action itself
does not return a URL.

### Play the file on Homey's own speaker

If your Homey has the local speaker feature, you can use
[Music Url Converter's setup](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Getting-Started#play-your-first-sound).
Connect **Get file URL**'s **URL** or **Cloud URL** tag to Music Url Converter's
**Play URL** action, in its **URL** field. Run the URL card first so playback
receives the newly created address.

[![Flow illustration connecting Get file URL to Music Url Converter and Homey's speaker](images/music-url-converter.svg)](images/music-url-converter.svg)

*Flow illustration, not a Homey screen. Connect the URL token to **Play URL**.*

Start with a short MP3 or WAV. Check the converter's
[accepted response types and size limits](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Formats-and-Limits):
the file extension alone is not enough, and your Homey must be able to download
the returned address. Large split MP3 playback can continue after the converter
card finishes, so do not use that completion as an end-of-track signal.

This connection is also recommended in the
[community discussion about audio files](https://community.homey.app/t/74911/7).

## Save text or HTML as a file

**Requires:** a working FTP Connection with write access.
**Save File from base64** expects base64-encoded bytes, not plain text.

### First test without a script

Copy this value into **File**, without adding quotes:

```text
MjA=
```

The saved HP2023 example **FTP Client Wiki - Save a text file** is disabled
and uses this value to create `temperature.txt`. It has not been run.

1. Add **Save File from base64** to a Flow you can run manually.
2. Select your FTP Connection and a writable test directory.
3. Paste the base64 value above into **File** and enter `temperature.txt`
   in the filename field.
4. Run the Flow, refresh the folder in **Repair**, and download the file.

[![Flow illustration showing the Base64 value MjA= saved as temperature.txt containing 20](images/save-text-file.svg)](images/save-text-file.svg)

*Flow illustration, not a Homey screen. The input is Base64 for the text
`20`, not an encrypted value.*

**Expected result:** `temperature.txt` contains exactly `20`.

### Generate content with HomeyScript

For longer or dynamic content, install
[HomeyScript](https://homey.app/a/com.athom.homeyscript/) and use its action that
returns a text token. For example:

```javascript
const text = '<!doctype html>' +
  '<html><body>' +
  '<p>Temperature: 20</p>' +
  '</body></html>';
return Buffer.from(text, 'utf8')
  .toString('base64');
```

Pass the returned text token to FTP Client's **File** field. Select the
destination directory and set the filename to `index.html`.

| Source | Connect to |
| --- | --- |
| HomeyScript action's returned text token | **Save File from base64**: **File** |

Connect the save action after the script completes. **Expected result:** the
downloaded `index.html` contains the HTML above and displays `Temperature: 20`
when opened in a browser. Saving HTML does not itself configure a web server
to host it.

For a text file containing just a value, encode that value in the same way:

```javascript
const value = '20';
return Buffer.from(value, 'utf8')
  .toString('base64');
```

Use `temperature.txt` as the destination filename. Replace the example value
with the value your Flow or script supplies. These saves replace the file;
they do not append readings to a log.

[![Flow illustration showing HomeyScript creating HTML, encoding it, and saving index.html through FTP Client](images/homeyscript-html-file.svg)](images/homeyscript-html-file.svg)

*Flow illustration, not a Homey screen. Pass the script's returned text
token to the FTP action's **File** field.*

See the [community HTML example](https://community.homey.app/t/70876/144).

## Export a file supplied by another app

**Requires:** an export-producing app and a working FTP Connection with write
access. Use the producer's base64 export format.

An **export** is a file containing data from another app, such as a log or a
list of variables. Here, the other app prepares the file and FTP Client saves it.

If another app returns an export as base64, pass that token directly into
**Save File from base64**. Set a filename with the extension matching the
actual export format, such as `.xlsx` for an Excel workbook.

For a scheduled Excel export, follow
[Simple (Sys) Log's FTP walkthrough](https://github.com/Qluster-IT/nl.qluster-it.SimpleSysLog/wiki/Flow-Actions#archive-the-log-to-ftp),
adapted from the [forum export example](https://community.homey.app/t/70876/110).
For variable reports, see
[BLL's variable-export example](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/App-FTP-Client#archive-bll-variables).

| Source | Connect to |
| --- | --- |
| Simple (Sys) Log: **Log**, exported as Excel (base64) | **Save File from base64**: **File** |
| BLL: **Variables**, exported as Excel (base64) | **Save File from base64**: **File** |

[![Flow illustration showing an app's Base64 export token saved as a matching file on FTP](images/app-export-to-ftp.svg)](images/app-export-to-ftp.svg)

*Flow illustration, not a Homey screen. Use an extension that matches the
exported bytes.*

**Expected result:** the saved `.xlsx` opens as an Excel workbook containing
the producer's exported records or variables. Test manually before enabling
a schedule. Prefer a fixed filename for a replaceable current report, or
varying filenames with a retention policy for an archive.

Do not base64-encode an already encoded token again. If the other app returns
binary data, it must first be converted to base64; treating raw binary as a
text response can corrupt the file.

## Save a Simple (Sys) Log export to FTP

Use the device-level **Save a Simple (Sys) Log export** action when you want
to archive a log directly to FTP. Unlike an export passed through a Flow
token, this action streams the export and does not put the entire file into a
Base64 token.

**Requires:** Simple (Sys) Log installed and running, a working FTP Connection
with write access, and Advanced Flow if you want to add an error path.

The saved HP2023 example **FTP Client Wiki - Direct log export** is disabled
and uses CSV at the FTP root as `wiki-log-export.csv`. It sends the action's
success output to an Info log and its error output to an Error log; it has not
been run.

1. Add **Save a Simple (Sys) Log export** and select the FTP Connection.
2. Choose **CSV**, **Excel (.xlsx)**, or **JSON**. For the saved example,
   choose **CSV**.
3. Optionally select a destination folder; the saved example uses the
   configured working-directory root.
4. Enter a filename, including a matching extension. The saved example uses
   `wiki-log-export.csv`.
5. Connect a manual trigger or schedule to the action. In Advanced Flow,
   connect success to an Info log and error to a separate Error log.
6. Save and review the Flow. When ready, enable it, then inspect and download
   the export in the Repair browser.

| Setting | Example |
| --- | --- |
| Format | CSV |
| Folder | Configured working-directory root |
| Filename | `wiki-log-export.csv` |

[![Flow illustration of the streamed log-export action with separate success and error paths](images/syslog-stream-export.svg)](images/syslog-stream-export.svg)

*Flow illustration, not a Homey screen. The export action sends the selected
file format directly to FTP.*

**Expected result:** the FTP folder contains a readable export. The action
waits for Simple (Sys) Log to prepare the file, then transfers it as a stream.
The export can fail if the app is not running or cannot prepare the selected
format. Fixed filenames replace the previous export; choose a retention policy
if you use a new filename for each run.

This action requires **Simple (Sys) Log** and **Better Logic Library** to be
running. See the [integration setup](App-Simple-Sys-Log) and its
[dedicated Flow-card reference](FTP-Connection-Flow-Actions-Save-Simple-Sys-Log-export).
For a base64 export token from another app or an older flow, use
[Save File from base64](Flow-Actions-Save-File-from-base64) instead.

## Monitor FTP availability

Use connection triggers for changes and a transfer-failure trigger for
individual errors. FTP status and the transfer-error alert are independent:
a failed file operation sets the alert but does not itself mean the FTP
server is unavailable.

The saved HP2023 example **FTP Client Wiki - Monitor FTP events** is disabled
and contains three independent trigger branches:

1. **FTP became ready** → add a Simple (Sys) Log Info entry.
2. **FTP became unavailable** → add a Simple (Sys) Log Warning entry.
3. **A transfer failed** → add a Simple (Sys) Log Error entry containing the
   **Operation**, **File path**, and **Reason** tokens.
4. Select the same FTP Connection device for each trigger and keep private
   URLs and credentials out of the log messages.
5. Save and review the Flow before enabling it. This example has not been run.

Use **Transfer error is active** in a separate Flow to check the latched alert,
and add **Clear transfer error** after it has been investigated. Add
**Check FTP connection now** when a Flow needs an immediate check; it reports
a Flow error if the check fails.

[![Flow illustration separating connection-status changes from transfer failures and the latched alert](images/monitor-ftp-events.svg)](images/monitor-ftp-events.svg)

*Flow illustration, not a Homey screen. Connection status and transfer alerts
are separate signals.*

**Expected result:** the ready/unavailable triggers run only when status
changes. The transfer-failure trigger runs for each failed operation, even
when the alert is already active. The alert remains active until cleared.
Status is checked at startup and then every five minutes by default; after
the first failed check, a retry runs after 15 seconds.

## Keep file operations inside a working directory

Set **Work (Default) Directory** on an FTP Connection, for example
`Homey/Automation`. FTP Client then shows this as `/` in the Repair browser
and treats it as the root for every device Flow operation.

1. Open a file action such as **Save File from base64**.
2. Choose a destination child folder, such as `exports`, in the folder picker.
3. Enter only the filename `temperature.txt` (or use a relative path).
4. Run the action and browse the root's `exports` folder in Repair.

[![Path illustration showing Homey/Automation as the configured FTP root and exports/file.csv as a relative path](images/working-directory-root.svg)](images/working-directory-root.svg)

*Path illustration, not a Homey screen. The physical root prefix is hidden
from Repair and the Flow picker.*

**Expected result:** FTP Client saves to
`Homey/Automation/exports/temperature.txt` on the server, while the browser
and Flow picker show the relative folder `exports`. Paths that escape above
the configured root are rejected. A picker value that already includes the
root remains accepted.

Leave the setting empty to use the FTP account's own server root. See
[Work (Default) Directory](FTP-Connection#work-default-directory) for path
rules and pairing details.

## Retrieve an image from an HTTP URL

**Requires:** Better Logic Library and a direct image address reachable from
Homey. An FTP Connection is not needed for this app-level card.

For a simple test, use the public logo address shown in the community example:

```text
https://etc.athom.com/logo/transparent/128.png
```

1. Add **Get an Image Token from URL** and enter that address.
2. Set **Available duration** to `60` seconds.
3. Connect its **Image** token to a compatible display or notification action,
   with no delay between the actions.

[![Flow illustration connecting a direct HTTP image URL to Get an Image Token from URL and a consumer action](images/http-image-token.svg)](images/http-image-token.svg)

*Flow illustration, not a Homey screen. Use a direct image URL and pass the
Image token immediately to its consumer.*

**Expected result:** the receiving action displays the Homey logo. Replace
the URL with your own direct image address once the token connection works.

Use **Get an Image Token from URL** with a direct HTTP/HTTPS image address,
then pass its **Image** output to a compatible action. Set **Available
duration** long enough for that action to finish. `0` keeps the token
registered until FTP Client restarts.

## Process several FTP images

**Advanced example:** a **loop** repeats the same steps for each item in a
list. Here, JSON Handler reads the list of image paths and processes them
one at a time. An **AVD** is an Advanced Virtual Device created with Device
Capabilities; its camera field can show an image.

**Requires:** a working FTP Connection, a folder containing known image files,
and JSON Handler. The linked AVD example also requires Device Capabilities
and Advanced Flow.

Use **Get files (JSON)** to obtain a JSON array of paths, then use JSON Handler
to process each item. For displaying the images on a virtual camera, follow
[Device Capabilities' FTP image walkthrough](https://github.com/Qluster-IT/nl.qluster-it.DeviceCapabilities/wiki/AVD-Camera-Fields#example-display-images-from-an-ftp-folder).
It covers the named loop, per-item image token, and **Set Camera Image** action.

| Source | Connect to |
| --- | --- |
| **Get files (JSON)**: **Files (JSON)** | JSON Handler loop: **Collection** |
| JSON Handler trigger: **Item as text** | **Get an Image Token**: filename/path |
| **Get an Image Token**: **Image** | AVD **Set Camera Image**: image-token input |

[![Flow illustration showing a JSON file list processed one image path at a time](images/ftp-image-loop.svg)](images/ftp-image-loop.svg)

*Flow illustration, not a Homey screen. Each loop iteration passes one path
to **Get an Image Token**.*

**Expected result:** each valid path produces an image update on the selected
AVD camera field. The field shows one image at a time; use a small collection
first and follow the linked example's timing and path-handling guidance.

Use known image files only. Pass each individual path, not the whole JSON
array, into **Get an Image Token**. Do not add the selected directory again
when a returned path already includes it. The walkthrough adapts the
developer's [collection-processing example](https://community.homey.app/t/70876/62).

## Handle errors and execution order

In Advanced Flow, connect the successful output of one action to the next
action that needs its result. For example, let the upload finish before running
**Get file URL** for that file. Placing cards next to each other without
connecting them does not make one wait for the other.

Connect relevant error outputs to a notification or logging action that
identifies the failed operation. Do not start the normal consuming action
from the error branch or treat a failed upload as a successful save.
Keep passwords and private download URLs out of notifications and logs.

[![Flow illustration showing success and error outputs going to separate actions](images/flow-error-handling.svg)](images/flow-error-handling.svg)

*Flow illustration, not a Homey screen. Continue normal processing only from
the success output.*

For a failed test, locate the first failing card, correct its input or server
configuration, and run the small test again. See [Troubleshooting](Troubleshooting)
for checks and verification steps. Avoid uncontrolled retries: a repeated save
may overwrite a file or create additional archive copies.

## Next steps

After a small example works, find its [individual card reference](Flows)
for argument details, and use [BLL coding](BLL-Coding) if filenames must vary.
If an example does not work, start with the matching
[troubleshooting symptom](Troubleshooting) before adding schedules or loops.
