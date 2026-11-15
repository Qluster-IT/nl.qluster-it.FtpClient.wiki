# Flows

[Home](Home) / Flows

Choose the card below that matches what you'd like your Flow to do. FTP Client
provides six **action** cards: these are the steps that carry out the work.
Start your Flow with a **trigger** from Homey or another app, such as a
doorbell press.

Each card's page explains which fields to fill in and which values you can
pass to the next action. These values are called **tokens**; an Image token
passes a picture, while a text token can hold a file link or encoded file contents.

## App flowcards

### Actions

You can use this card without adding an FTP Connection device.
See the [Actions index](Flow-Actions).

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
| [Get files (JSON)](Flow-Actions-Get-files-JSON) | Get a list of file and folder locations for another app. |
| [Get an Image Token](Flow-Actions-Get-an-Image-Token) | Retrieve an FTP image for another Flow action. |
| [Save File from base64](Flow-Actions-Save-File-from-base64) | Decode base64 data and upload the resulting file. |
| [Save Image Token](Flow-Actions-Save-Image-Token) | Upload an image supplied by another card or app. |

## Related guides

- [Examples](Examples) — camera snapshots, media playback, and file exports.
- [BLL coding](BLL-Coding) — dynamic filenames and supported expression fields.

In Advanced Flow, connect the cards in the order they need to run. If one card
uploads a file and another opens it, let the upload finish before the next
card starts.
