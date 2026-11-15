# Getting started

[Home](Home) / Getting started

**On this page**

- [Requirements](#requirements)
- [Add an FTP connection](#add-an-ftp-connection)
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
- The server's hostname or IP address, port, and login details.
- An FTP account with access to the intended folder. Uploads, renames, moves,
  and deletions also require the corresponding server permissions.

Use your own server address and credentials. Filenames such as
`ftpclient-test.txt` below are sample names; choose an unused test location
so you do not replace an existing file.

## Add an FTP connection

1. In Homey, add a device and choose **FTP Connection** from FTP Client.
2. Select a server if it appears in the discovered-device list. FTP Client can
   find FTP servers advertising themselves on the local network and checks for
   the Micro Web Server and HTTP/FTP Server integrations on Homey.
3. If the server is not listed, choose the custom FTP connection and enter its
   address and port in the device settings after pairing.
4. Enter the username and password required by the server. For anonymous FTP,
   use the credentials expected by that server.
5. If the server requires FTPS, enable **Secure**. Only enable **Allow
   incorrect certificate** when you trust the server and its certificate cannot
   be validated.
6. Save the settings and open the device's **Repair** view to browse its files.

The default FTP port is **21**. Your server may use a different port; use the
port configured on that server.

**Expected result:** the Repair view shows the folders/files accessible to
the FTP account, or an empty directory if it contains nothing yet. Pairing
alone does not prove that the address or login works. If the listing fails,
follow [connection troubleshooting](Troubleshooting#the-device-cannot-connect).

## Verify your first file transfer

Do this before building a larger Flow. It verifies the connection, write
permissions, and download access using a harmless text file.

1. Create a small text file named `ftpclient-test.txt` on your computer or
   phone, containing `FTP Client test`.
2. Open the FTP Connection's **Repair** view and choose a writable test folder.
3. Right-click or long-press inside the folder, choose **Upload file(s)**,
   and select the test file. Selection starts the upload immediately.
4. Wait for the loading overlay to finish, then refresh the folder.
5. Download `ftpclient-test.txt` using its download control and open it.

**Expected result:** the uploaded file appears in the chosen folder and the
downloaded copy contains exactly `FTP Client test`. This confirms a basic
round trip, not every possible file size or format.

If the upload fails, check
[upload troubleshooting](Troubleshooting#upload-selection-has-no-confirmation-button).
If the download fails, check
[URL troubleshooting](Troubleshooting#a-file-url-or-download-cannot-be-opened).
Delete only the test file when finished.

## Browse and manage files

Open the FTP Connection device's **Repair** view. The browser starts at the
directory the FTP server exposes to the account.

> [!WARNING]
> Deleting a file or folder can permanently remove its contents. Check the
> selected item before deleting; FTP Client cannot undo the deletion.

- Use the list and grid controls to change the display.
- Open a folder to browse it. Use the parent-folder control to move up.
- Use a folder's controls or context menu to create, rename, or delete folders,
  or upload one or more files into it.
- Use a file's controls or context menu to download, rename, or delete it.
- Drag a file or folder onto another folder to move it. On a phone or tablet,
  select the item first, then begin dragging.

![Folder context menu with Delete, Rename, New, and Upload file(s) controls](images/folder-context-menu.png)

*Historical [developer screenshot](https://community.homey.app/t/70876/11).
Look for **Upload file(s)** in the folder context menu. The surrounding
Homey interface is in Dutch and may differ from your version.*

Right-click or long-press within a folder to access its upload command,
including when the folder is empty.

Selecting files in the upload picker starts the upload; there is no separate
confirmation button. Wait for the operation to complete, then refresh the
folder to check the result.

## Use the Flow cards

FTP Client's action cards can create temporary URLs, list files, create image
tokens, and save data to an FTP server. See [Flows](Flows) for app-level cards
and [FTP Connection Flowcards](FTP-Connection-Flowcards) for device-specific cards,
with arguments, outputs, and examples on each card's page.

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

## Connect a NAS or another FTP server

Enable FTP or FTPS on the server and give the account permission to access the
intended folders. Enter only the hostname or IP address in **IP or hostname**,
not a URL or a directory such as `192.0.2.10/photos`.

For Synology discovery, the community topic recommends enabling Bonjour
(mDNS) under **File Services → Advanced**; the exact menu depends on DSM.
If discovery is unavailable, a custom connection works without it.

**FTPS and SFTP are different protocols.** FTP Client supports FTP and FTPS,
not SSH-based SFTP. Enabling **Secure** does not make an SFTP server compatible.

## Next steps

- [Verify a small file transfer](#verify-your-first-file-transfer) after choosing
  any of the server setups above.
- Try [saving a text file from a Flow](Examples#first-test-without-a-script).
- Use the [Flowcard tables](Flows) to choose the next action for your workflow.
