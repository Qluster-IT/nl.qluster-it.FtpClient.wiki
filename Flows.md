# Flows

FTP Client provides six **action** cards. Start your Flow with a trigger
from Homey or another app.

## App flowcards

### Actions

These cards are available at app level. See the [Actions index](Flow-Actions).

| Card | Purpose |
| --- | --- |
| [Get an Image Token from URL](Flow-Actions-Get-an-Image-Token-from-URL) | Create an Image token from an HTTP/HTTPS image address. |

## Device flowcards

### FTP Connection

These cards use an [FTP Connection device](FTP-Connection) to access its server.
See [FTP Connection Flowcards](FTP-Connection-Flowcards) for the device's
Flowcard overview.

#### Actions

| Card | Purpose |
| --- | --- |
| [Get file URL](Flow-Actions-Get-file-URL) | Download a file and return local and cloud URL tokens. |
| [Get files (JSON)](Flow-Actions-Get-files-JSON) | List directory paths as a JSON text token. |
| [Get an Image Token](Flow-Actions-Get-an-Image-Token) | Retrieve an FTP image for another Flow action. |
| [Save File from base64](Flow-Actions-Save-File-from-base64) | Decode base64 data and upload the resulting file. |
| [Save Image Token](Flow-Actions-Save-Image-Token) | Upload an image supplied by another card or app. |

## Related guides

- [Examples](Examples) — camera snapshots, media playback, and file exports.
- [BLL coding](BLL-Coding) — dynamic filenames and supported expression fields.

Cards returning image or text tokens can pass those outputs to subsequent
actions in Advanced Flow. Connect the actions in sequence when a later card
depends on an earlier upload or download finishing.
