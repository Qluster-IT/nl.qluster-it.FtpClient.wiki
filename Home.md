# FTP Client manual

FTP Client connects Homey to FTP servers so you can browse and manage their files
from the Homey app or web app. Use Flow cards to pass files to other Homey
actions, generate file URLs, or create and save image tokens.

| I want to… | Start here |
| --- | --- |
| Add a server and open its file browser | [Getting started](Getting-Started) |
| Check that my first upload and download work | [First file transfer](Getting-Started#verify-your-first-file-transfer) |
| Configure a connection or its file URLs | [FTP Connection device](FTP-Connection) |
| Browse, upload, download, or organize files | [Devices](Devices) |
| Find the right app or device Flow card | [Flows](Flows) |
| Save camera snapshots, play audio, or export text | [Examples](Examples) |
| Fix a connection or file-access problem | [Troubleshooting](Troubleshooting) |

## What you can do

- Browse an FTP server's folders and files from a Homey device's repair view.
- Create, rename, move, upload, download, and delete folders and files.
- Use Flow cards to get file URLs, list files as JSON, create image tokens, and
  save base64 data or image tokens to the server.
- Connect to servers discovered on the network or enter a custom server.

## Before you start

FTP Client is for a **local Homey** and requires a server that Homey can reach
over the network. The FTP server must be running and its address, port, and
credentials must be available.

FTP Client depends on the **Better Logic Library** app for resources used by
the file browser and URL features.
[Install Better Logic Library](https://homey.app/a/net.i-dev.betterlogic/)
and enable it on Homey as well as FTP Client.

**Recommended first visit:** follow [Getting started](Getting-Started) to
connect a server and verify a small file transfer. Then try the
[text-file example](Examples#save-text-or-html-as-a-file) before building
larger exports or camera workflows.

### Terms used in this manual

- **FTP Connection:** the Homey device storing one server connection.
- **Repair view:** the device's file-management screen in Homey.
- **Flow card:** an action you add to a Homey Flow.
- **Token:** a value passed between cards. An Image token contains an image
  source; a URL or base64 token is text. Use the type the receiving card expects.
- **Base64:** an encoding for passing file bytes as text, not encryption.

This manual describes the app's current development version. The available
settings and Flow cards can change between app versions.

## File browser at a glance

![FTP Client repair view showing folders and audio files in a grid](images/file-browser-grid.png)

*Historical [developer screenshot](https://community.homey.app/t/70876/11).
The list/grid controls are at the top; folders and files appear below.
The surrounding Homey interface is in Dutch and may differ from your version.*

## Installation and support

- [Install FTP Client](https://homey.app/a/nl.qluster-it.FtpClient/).
- Read the [FTP Client community topic](https://community.homey.app/t/70876)
  for discussions and user examples.
- Report reproducible bugs or request features in the
  [GitHub issue tracker](https://github.com/Qluster-IT/nl.qluster-it.FtpClient/issues).
  Older forum posts refer to Bitbucket; the project has moved to GitHub.
