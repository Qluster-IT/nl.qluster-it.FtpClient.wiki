# Getting started

## Requirements

- A local Homey that can connect to the FTP server.
- FTP Client and the Better Logic Library app installed on Homey. Better Logic
  Library supplies resources used by the file browser and URL features.
- The server's hostname or IP address, port, and login details.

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

## Use Micro Web Server on Homey

FTP Client can connect to the FTP server provided by the Micro Web Server app:

1. Install Micro Web Server on Homey.
2. In Micro Web Server's settings, enable its FTP server and enable autostart.
3. Add an **FTP Connection** in FTP Client and select **Micro Web Server** when
   it appears in the discovered-device list.
4. Open the device's **Repair** view to manage files stored on Homey.

FTP Client checks for this local service on port `5081`.

## Browse and manage files

Open the FTP Connection device's **Repair** view. The browser starts at the
directory the FTP server exposes to the account.

- Use the list and grid controls to change the display.
- Open a folder to browse it. Use the parent-folder control to move up.
- Use a folder's controls or context menu to create, rename, or delete folders,
  or upload one or more files into it.
- Use a file's controls or context menu to download, rename, or delete it.
- Drag a file or folder onto another folder to move it. On a phone or tablet,
  select the item first, then begin dragging.

Deleting a folder can remove its contents. Confirm the deletion carefully; it
cannot be undone from FTP Client.

## Use the Flow cards

FTP Client's action cards can create temporary URLs, list files, create image
tokens, and save data to an FTP server. See [Flow actions](Flow-Actions) for
arguments, outputs, and examples.
