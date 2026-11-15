# Examples

These workflows build on examples discussed in the
[FTP Client community topic](https://community.homey.app/t/70876), with details
checked against the current app. Other apps supply the triggers and consuming
actions; their exact card names can vary.

## Save a camera snapshot to a NAS

1. Add an FTP Connection for the NAS and verify that you can upload a file from
   its repair view.
2. Start a Flow from a doorbell event or another camera-related trigger.
3. Obtain an **Image** token from the camera app.
4. Add FTP Client's **Save Image Token** action and supply that Image token.
5. Select the destination folder and enter a filename such as
   `doorbell-{[ Date.now() ]}.jpg` in the filename field.

The filename is your chosen destination name, not automatically the camera
token's name. Include an appropriate file extension. Reusing a fixed name
replaces the existing file rather than keeping a snapshot history.

To show the saved image later, use **Get an Image Token** with that same
directory and filename, then pass its Image output to an action that accepts
image tokens. If you need precisely the same snapshot in several actions,
reuse the original Image token rather than asking the camera for new snapshots.

See the [snapshot-saving discussion](https://community.homey.app/t/70876/93)
and [BLL coding](BLL-Coding).

## Play an audio file on a speaker

1. Upload a playable audio file to your FTP server, using the repair view.
2. Add **Get file URL**, select the FTP Connection and the audio file.
3. Connect its output to your speaker app's action that accepts an audio URL.
4. Use **URL** or **Cloud URL**, depending on which address the speaker can reach.

The speaker must support the audio format and the returned URL. The community
topic demonstrates Sonos playback; that does not guarantee every player accepts
the same URL. Generate the URL just before playback rather than storing a
temporary link for later use.

Saving a base64 audio file works too: run **Save File from base64** first,
then **Get file URL** after the upload completes. The save action itself
does not return a URL.

## Save text or HTML as a file

**Save File from base64** expects base64-encoded bytes, not plain text. For
example, run this in HomeyScript's action that returns a text token:

```javascript
const text = '<!doctype html><html><body><p>Temperature: 20</p></body></html>';
return Buffer.from(text, 'utf8').toString('base64');
```

Pass the returned text token to FTP Client's **File** field. Select the
destination directory and set the filename to `index.html`.

For a text file containing just a value, encode that value in the same way:

```javascript
const value = '20';
return Buffer.from(value, 'utf8').toString('base64');
```

Use `temperature.txt` as the destination filename. Replace the example value
with the value your Flow or script supplies. These saves replace the file;
they do not append readings to a log.

See the [community HTML example](https://community.homey.app/t/70876/144).

## Export a file supplied by another app

If another app returns an export as base64, pass that token directly into
**Save File from base64**. Set a filename with the extension matching the
actual export format, such as `.xlsx` for an Excel workbook.

For a scheduled Excel export, follow
[Simple (Sys) Log's FTP walkthrough](https://github.com/Qluster-IT/nl.qluster-it.SimpleSysLog/wiki/Flow-Actions#archive-the-log-to-ftp),
adapted from the [forum export example](https://community.homey.app/t/70876/110).
For variable reports, see
[BLL's variable-export example](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/App-FTP-Client#archive-bll-variables).

Do not base64-encode an already encoded token again. If the other app returns
binary data, it must first be converted to base64; treating raw binary as a
text response can corrupt the file.

## Retrieve an image from an HTTP URL

Use **Get an Image Token from URL** with a direct HTTP/HTTPS image address,
then pass its **Image** output to a compatible action. Set **Available
duration** long enough for that action to finish. `0` keeps the token
registered until FTP Client restarts.

![FTP Client URL-to-image action showing its Image output token](images/image-url-action.png)

*Developer's [original Flow screenshot](https://community.homey.app/t/70876/74),
in Dutch. It shows a 30-second availability period.*

## Process several FTP images

Use **Get files (JSON)** to obtain a JSON array of paths, then use JSON Handler
to process each item. For displaying the images on a virtual camera, follow
[Device Capabilities' FTP image walkthrough](https://github.com/Qluster-IT/nl.qluster-it.DeviceCapabilities/wiki/AVD-Camera-Fields#example-display-images-from-an-ftp-folder).
It covers the named loop, per-item image token, and **Set Camera Image** action.

Use known image files only. Pass each individual path, not the whole JSON
array, into **Get an Image Token**. Do not add the selected directory again
when a returned path already includes it. The walkthrough adapts the
developer's [collection-processing example](https://community.homey.app/t/70876/62).
