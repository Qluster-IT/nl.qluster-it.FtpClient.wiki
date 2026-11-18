# Flows

[Home](Home) / Flows

Choose a card below that matches what you want your Flow to do. FTP Client
provides one app-level action and device-level triggers, conditions, and
actions. A trigger starts a Flow, a condition checks a value, and an action
does work.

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
Flowcard overview and dedicated group indexes.

#### Triggers

| Card | Purpose |
| --- | --- |
| [FTP became ready](FTP-Connection-Flow-Triggers-FTP-became-ready) | Start a Flow when the device's status changes to Ready. |
| [FTP became unavailable](FTP-Connection-Flow-Triggers-FTP-became-unavailable) | Start a Flow when two consecutive checks report the configured root unavailable. |
| [A transfer failed](FTP-Connection-Flow-Triggers-A-transfer-failed) | Start a Flow after an FTP upload or download fails, with operation, relative path, and reason tokens. |

#### Conditions

| Card | Purpose |
| --- | --- |
| [FTP is ready](FTP-Connection-Flow-Conditions-FTP-is-ready) | Check whether the current FTP status is Ready. |
| [Transfer error is active](FTP-Connection-Flow-Conditions-Transfer-error-is-active) | Check whether the transfer-error alert is currently latched. |

#### Actions

| Card | Purpose |
| --- | --- |
| [Check FTP connection now](FTP-Connection-Flow-Actions-Check-FTP-connection-now) | Check whether Homey can connect to and list the configured root now. |
| [Clear transfer error](FTP-Connection-Flow-Actions-Clear-transfer-error) | Reset the latched transfer-error alert. |
| [Get file URL](Flow-Actions-Get-file-URL) | Download a file and return local and cloud URL tokens. |
| [Get files (JSON)](Flow-Actions-Get-files-JSON) | Return the selected folder's root-relative paths as JSON. |
| [Get an Image Token](Flow-Actions-Get-an-Image-Token) | Retrieve an FTP image for another Flow action. |
| [Save File from base64](Flow-Actions-Save-File-from-base64) | Decode base64 data and upload the resulting file. |
| [Save file from URL](FTP-Connection-Flow-Actions-Save-file-from-URL) | Stream a file from an HTTP, HTTPS, or FTP source URL to the destination server. |
| [Save Image Token](Flow-Actions-Save-Image-Token) | Upload an image supplied by another card or app. |
| [Save a Simple (Sys) Log export](FTP-Connection-Flow-Actions-Save-Simple-Sys-Log-export) | Stream a CSV, Excel, or JSON export to FTP without passing it as a Flow token. |

## Related guides

- [Examples](Examples) — camera snapshots, media playback, and file exports.
- [BLL coding](BLL-Coding) — dynamic filenames and supported expression fields.

In Advanced Flow, connect cards in the order they need to run. If one card
uploads a file and another opens it, let the upload finish before the next
card starts. For health checks, use the status triggers and conditions; a
transfer error is a separate alert and does not mean the server is unavailable.
