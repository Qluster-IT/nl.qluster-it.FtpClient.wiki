# FTP Client manual

FTP Client connects Homey to FTP servers so you can browse and manage their files
from the Homey app or web app. Use Flow cards to pass files to other Homey
actions, generate file URLs, or create and save image tokens.

| I want to… | Start here |
| --- | --- |
| Add a server and open its file browser | [Getting started](Getting-Started) |
| Configure a connection or its file URLs | [FTP Connection device](FTP-Connection) |
| Browse, upload, download, or organize files | [Devices](Devices) |
| Use FTP files in a Flow | [FTP Connection Flowcards](FTP-Connection-Flowcards) |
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
the file browser and URL features. Install and enable Better Logic Library on
Homey as well as FTP Client.

This manual describes the app's current development version. The available
settings and Flow cards can change between app versions.

## File browser at a glance

![FTP Client repair view showing folders and audio files in a grid](images/file-browser-grid.png)

*Original screenshot from the developer's [community topic](https://community.homey.app/t/70876/11).
The surrounding Homey interface and language may differ in your version.*

## Installation and support

- [Install FTP Client](https://homey.app/a/nl.qluster-it.FtpClient/).
- Read the [FTP Client community topic](https://community.homey.app/t/70876)
  for discussions and user examples.
- Report reproducible bugs or request features in the
  [GitHub issue tracker](https://github.com/Qluster-IT/nl.qluster-it.FtpClient/issues).
  Older forum posts refer to Bitbucket; the project has moved to GitHub.
