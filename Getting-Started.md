# Getting started

[Home](Home) / Getting started

Let's connect your server and check that you can upload and download a small
file. You don't need to create a Flow for this first test. On a phone, tap an
illustration to open the full-size image for zooming.

[![The actual Save file card with a small example and destination filename](images/save-text-file-browser.png)](images/save-text-file-browser.png)

*The actual Save file card with a small example and destination filename. It is saved but disabled, and has not been run; follow this page to make your own first transfer.*

**On this page**

- [Requirements](#requirements)
- [Add an FTP connection](#add-an-ftp-connection)
- [Choose a working directory](#choose-a-working-directory)
- [Verify your first file transfer](#verify-your-first-file-transfer)
- [Browse and manage files](#browse-and-manage-files)
- [Use the Flow cards](#use-the-flow-cards)
- [Micro Web Server](#use-micro-web-server-on-homey)
- [HTTP/FTP Server](#use-httpftp-server-on-homey)
- [NAS or another server](#connect-a-nas-or-another-ftp-server)
- [Next steps](#next-steps)

## Requirements

- A local Homey that can connect to the FTP server.
- [FTP Client](https://homey.app/a/nl.qluster-it.FtpClient/) and
  [Better Logic Library](https://homey.app/a/net.i-dev.betterlogic/) installed
  and running on Homey. Better Logic Library supplies resources used by the
  file browser and URL features.
- The server's address, port, username, and password. The address can be its
  network name (**hostname**) or a numeric **IP address**. The **port** is the
  connection number used by the FTP server, often `21`. You can find these
  details in the server's settings.
- An FTP account with access to the intended folder. Uploads, renames, moves,
  and deletions also require the corresponding server permissions.

Use your own server address and login details. Filenames such as
`ftpclient-test.txt` below are sample names; choose an unused test location
so you do not replace an existing file.

## Add an FTP connection

1. In Homey, add a device and choose **FTP Connection** from FTP Client.
2. Select a server if it appears in the discovered-device list. FTP Client can
   find FTP servers advertising themselves on the local network and checks for
   the Micro Web Server and HTTP/FTP Server integrations on Homey.
3. If the server is not listed, choose **Custom FTP Client** and enter its
   hostname or IP address and port.
4. Enter the username and password required by the server. For anonymous FTP,
   use the credentials expected by that server.
5. FTP Client tries certificate-verified secure FTP first, then plain FTP if
   the secure attempt fails. It saves the mode that succeeds. Prefer FTPS with
   a valid certificate; see
   [connection security](FTP-Connection#connection-security).
6. Choose the **Work (Default) Directory** root, or leave it empty to use the
   FTP account's server root. FTP Client checks that it can list this folder
   before adding the device.
7. Open the device's **Repair** view to browse its files.

[![The actual FTP Client pairing form](images/server-connection-browser.png)](images/server-connection-browser.png)

*The actual FTP Client pairing form. Start with your server address and port, then review the security settings described on this page; no connection was submitted.*


The default FTP port is **21**. Your server may use a different port; use the
port configured on that server.

**Expected result:** the Repair view shows the folders/files accessible inside
the configured root, or an empty directory if that folder contains nothing.
If the listing fails, follow
[connection troubleshooting](Troubleshooting#the-device-cannot-connect).

## Choose a working directory

The optional **Work (Default) Directory** becomes the root for both the Repair
browser and all Flow operations on this device. For example, if you enter
`Homey/Automation`, the browser opens there and shows it as `/`. File pickers,
JSON paths, uploads, downloads, renames, and deletions stay inside that folder.
You cannot browse above it or rename or delete the root itself.

Leave the setting empty to use the FTP account's server root. Existing saved
Flow picker choices that already include the configured root continue to
work; FTP Client displays their paths relative to the root.

[![Actual FTP cards using a folder and file path relative to the configured working directory](images/ftp-image-loop-browser.png)](images/ftp-image-loop-browser.png)

*Actual FTP cards using a folder and file path relative to the configured working directory. This saved example is disabled and has not been run.*

See the [working-directory example](Examples#keep-file-operations-inside-a-working-directory)
for how a selected folder and a filename combine.

## Verify your first file transfer

This small test checks that Homey can connect, save a file, and download it
again. Use an unused test filename so you don't replace anything important.

1. Create a small text file named `ftpclient-test.txt` on your computer or
   phone, containing `FTP Client test`.
2. Open the FTP Connection's **Repair** view and choose a writable test folder.
3. Right-click or long-press inside the folder, choose **Upload file(s)**,
   and select the test file. Selection starts the upload immediately.
4. Watch the upload progress and wait for the transfer to finish. You can
   select multiple files; FTP Client uploads them one at a time.
5. Refresh the folder, then download `ftpclient-test.txt` using its download
   control and open it.

**Expected result:** the uploaded file appears in the chosen folder and the
downloaded copy contains exactly `FTP Client test`. You now know that a small
upload and download work; test larger files separately.

If the upload fails, check
[upload troubleshooting](Troubleshooting#upload-selection-has-no-confirmation-button).
If the download fails, check
[URL troubleshooting](Troubleshooting#a-file-url-or-download-cannot-be-opened).
Delete only the test file when finished.

## Browse and manage files

Open the FTP Connection device's **Repair** view. The browser starts at its
configured **Work (Default) Directory**, or at the FTP account's starting
directory when the setting is empty.

> [!WARNING]
> Deleting a file or folder can permanently remove its contents. Check the
> selected item before deleting; FTP Client cannot undo the deletion.

- Use the list and grid controls to change the display. Search filters the
  loaded current folder by name; it does not search inside subfolders.
- Open a folder to browse it. Use the parent-folder control to move up.
- Use a folder's controls or context menu to create, rename, or delete folders,
  or upload one or more files into it.
- Use a file's controls or context menu to download, rename, or delete it.
- Drag a file or folder onto another folder to move it. On a phone or tablet,
  select the item first, then begin dragging.

[![The actual FTP device menu: choose Repair to open the file browser and reach its upload controls](images/repair-upload-browser.png)](images/repair-upload-browser.png)

*The actual FTP device menu: choose Repair to open the file browser and reach its upload controls. No file was uploaded.*


Right-click or long-press within a folder to access its upload command,
including when the folder is empty. Choose files in the upload dialog to
start the upload. A progress indicator shows the file being transferred;
uploads run one at a time. Refresh the folder to check the result.

## Use the Flow cards

Once the file transfer works, you can let Flows do the work for you. FTP
Client's cards can create temporary file links, list files, pass images to
another card, save files, archive a Simple (Sys) Log export, and monitor FTP
health. See [Flows](Flows) for the complete card list and
[FTP Connection Flowcards](FTP-Connection-Flowcards) for device cards.

For complete workflows, see [Examples](Examples) and
[BLL coding](BLL-Coding).

## Use Micro Web Server on Homey

FTP Client can connect to the FTP server provided by the Micro Web Server app:

1. Install [Micro Web Server](https://homey.app/a/com.sdn.webserver/) on Homey.
2. In Micro Web Server's settings, enable its FTP server and enable autostart.
3. Add an **FTP Connection** in FTP Client and select **Micro Web Server** when
   it appears in the discovered-device list.
4. Open the device's **Repair** view to manage files stored on Homey.

FTP Client checks for this local service on port `5081`.

[![The actual FTP Client pairing form, with an example hostname](images/server-connection-browser.png)](images/server-connection-browser.png)

*The actual FTP Client pairing form, with an example hostname. Enter the companion server address and FTP port here after setting up that server as described; no connection was submitted.*

Micro Web Server's HTTP hosting is for your local network. Do not expose it
to the internet by forwarding ports just to use FTP Client. See its
[App Store guide](https://homey.app/a/com.sdn.webserver/) for the server's
setup and limitations.

## Use HTTP/FTP Server on Homey

An alternative is [HTTP/FTP Server](https://homey.app/a/net.weejewel.ftpserver/),
which offers separate users and a home directory for each account:

1. Install it and open its app configuration to create an FTP user.
2. Add an FTP Connection and select **HTTP/FTP Server**.
3. Enter the user's credentials when prompted.
4. Open **Repair** to browse the files accessible to that account.

FTP Client checks for this server on port `2100`. Check the server app's
current Homey compatibility before installing it.

[![The actual FTP Client pairing form, with an example hostname](images/server-connection-browser.png)](images/server-connection-browser.png)

*The actual FTP Client pairing form, with an example hostname. Enter the companion server address and FTP port here after setting up that server as described; no connection was submitted.*

## Connect a NAS or another FTP server

A **NAS** is a network storage device. You can connect it just like another
FTP server once its FTP service is enabled.

Enable FTP or FTPS on the server and give the account permission to access the
intended folders. Enter only the hostname or IP address in **IP or hostname**,
not a URL or a directory such as `192.0.2.10/photos`.

For automatic discovery on a Synology NAS, the community topic recommends
enabling **Bonjour (mDNS)** under **File Services → Advanced**. This lets
devices find the service on your network. The exact menu depends on **DSM**,
Synology's management software.
If discovery is unavailable, a custom connection works without it.

**FTPS and SFTP are different protocols.** FTP Client supports FTP and FTPS,
not SSH-based SFTP. Enabling **Secure** does not make an SFTP server compatible.

## Next steps

- [Verify a small file transfer](#verify-your-first-file-transfer) after choosing
  any of the server setups above.
- Try [saving a text file from a Flow](Examples#first-test-without-a-script).
- Use the [Flowcard tables](Flows) to choose the next action for your workflow.
- See [monitor FTP availability](Examples#monitor-ftp-availability) to build
  a Flow around connection changes.
