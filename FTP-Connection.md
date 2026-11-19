# FTP Connection device

[Devices](Devices) / FTP Connection

Think of an FTP Connection as your saved connection to one server. It keeps
the address and login details in Homey, so you can browse files or use that
server in a Flow without entering them each time.

**On this page**

- [Pairing](#pairing)
- [Work (Default) Directory](#work-default-directory)
- [Device settings](#device-settings)
- [Status and transfer alerts](#status-and-transfer-alerts)
- [URL modes](#url-modes)
- [File browser](#file-browser)
- [Uploads and temporary downloads](#uploads-and-temporary-downloads)
- [File icons](#file-icons)
- [Choosing transfer settings](#choosing-transfer-settings)
- [Connection security](#connection-security)
- [Next steps](#next-steps)

## Pairing

Pairing means adding the connection as a device in Homey. If this is your first
connection, follow the steps in [Getting started](Getting-Started#add-an-ftp-connection).

FTP Client may list FTP servers discovered on the local network. It also checks
for supported local services, including Micro Web Server and HTTP/FTP Server.
Select the matching server to pair it. The app tries certificate-verified
secure FTP first, then plain FTP if the secure attempt fails. It saves the
connection mode that succeeds.

If your server is not discovered, choose **Custom FTP Client**, enter its
hostname or IP address and port, then provide the username and password.
Choose the root directory before pairing finishes; FTP Client verifies it can
list that folder. See
[Getting started](Getting-Started#add-an-ftp-connection).

[![The actual FTP Client pairing form](images/server-connection-browser.png)](images/server-connection-browser.png)

*The actual FTP Client pairing form. Start with your server address and port, then review the security settings described on this page; no connection was submitted.*


### Work (Default) Directory

The optional **Work (Default) Directory** is the root for the Repair browser
and every Flow operation on this device. Set it during pairing or change it
later in device settings. The directory must be accessible and listable.

For example, if the root is `Homey/Automation`, the browser shows that folder's
contents as `/`. A selected child such as `exports` is displayed as
`exports`, without the physical root prefix. Flow paths can be relative to
the root, and saved picker choices that already include the root remain
supported. Paths that resolve above the root are rejected. The root itself
cannot be renamed, deleted, moved, uploaded to as a file, or downloaded as a
file. Leave the field empty to use the FTP account's server root.

## Device settings

Open the device settings for your FTP Connection in Homey to change these
options. Save your changes, then reopen **Repair** to check the connection.

| Setting | Purpose |
| --- | --- |
| **IP or hostname** | The server's numeric network address or network name. Enter the address only, without a folder or `ftp://`. |
| **Port** | The connection number used by the FTP server; the default is `21`. |
| **Username** | Account used to log in. |
| **Password** | Password for the account. |
| **Secure** | Connect using FTPS. Enable this if the server requires encrypted FTP. |
| **Allow incorrect certificate** | Permit a certificate that cannot be validated when using FTPS. This reduces connection security; enable it only for a server you trust. |
| **Work (Default) Directory** | Root folder for the Repair browser and all Flow file operations. Leave empty to use the FTP account's server root. |
| **FTP status check interval (minutes)** | How often to check whether the configured FTP root can be listed. Default: `5` minutes; allowed range: `1`–`1440` minutes. |
| **Download Time (Seconds)** | How long FTP Client keeps temporary data for repair-view file downloads and image tokens made from FTP files. The default is `60` seconds. |
| **URLs used for icons and images** | Select how the file browser obtains its icons: local HTTP, the Homey local HTTPS address, or the Homey cloud HTTPS address. |
| **URLs used for downloading files** | Select the URL mode used for file downloads from the repair view. |
| **URLs for file links** | Select the URL mode used by FTP-file image token generation. |

### Status and transfer alerts

The device shows two separate capabilities:

| Capability | Meaning |
| --- | --- |
| **FTP status** | `Checking` while a check runs, `Ready` when Homey can connect and list the configured root, or `Unavailable` after two consecutive failed checks. |
| **Transfer error** | `No` until an upload or download fails; then `Yes` until you clear it. It is an alert latch, not a live connection status. |

FTP Client checks the root when the device starts and then at the configured
interval. After the first failed check, it retries after 15 seconds before
reporting **Unavailable**. A transfer failure does not directly mark the
connection unavailable. Use **Check FTP connection now** for an immediate
check, **FTP is ready** as a Flow condition, and the **FTP became ready** or
**FTP became unavailable** triggers for state changes.

[![FTP Client Flow card example: Status and transfer alerts](images/ftp-status-light-browser.png)](images/ftp-status-light-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*


Every failed upload or download also fires **A transfer failed**, including
when the transfer-error alert is already set. Its tokens contain the
operation, a path relative to the configured root, and a short safe reason.
Clear the alert with **Clear transfer error** after investigating. See the
[monitoring examples](Examples#monitor-ftp-availability) and the dedicated
[Flowcard references](FTP-Connection-Flowcards).

### URL modes

These options choose how your browser, device, or app reaches files through
Homey. **HTTP** uses an unencrypted connection; **HTTPS** uses an encrypted
one. The settings label calls the encrypted options **SSL**.

- **Local:** HTTP through Homey's local address. Choose it for a client that
  can reach Homey on the local network. HTTP does not encrypt the transfer.
- **Local (SSL):** HTTPS through Homey's local hostname. Choose it for local
  access when HTTPS is needed; the device opening the link must be able to
  find and connect to Homey using that network name.
- **Cloud (SSL):** HTTPS through Homey's cloud connection. Choose it for
  remote access when a local address cannot be reached. It depends on the
  cloud connection being available.

[![The actual Get URL card for a selected file](images/audio-playback-browser.png)](images/audio-playback-browser.png)

*The actual Get URL card for a selected file. Choose how its links are generated in the device settings described on this page; this saved example is disabled and has not been run.*


The three URL settings are independent. For example, you can load picker icons
locally while downloading files from the repair view using Cloud (SSL).
They do not select the output of **Get file URL**, which returns separate
**URL** and **Cloud URL** tokens.

When using the repair view away from home, choose **Cloud (SSL)** for file
downloads. If icons also fail to load remotely, use Cloud (SSL) for icons too.
Local HTTPS still requires access to your home network.

## File browser

For this device's action cards, see
[FTP Connection Flowcards](FTP-Connection-Flowcards). Each card has a dedicated page
under the device's [Actions index](FTP-Connection-Flow-Actions).

The browser is available from the device's **Repair** view in Homey. It opens
at the configured root and can:

- List folders and files, and switch between grid and list views.
- Search the loaded current folder by filename.
- Create folders and rename, move, and delete files or folders.
- Upload multiple files to the selected folder with per-file progress.
- Download a file by opening it or using its download control.

Right-click an item to open its context menu on desktop. On touch devices, use
the item's controls or press and hold where the Homey interface supports it.
Folder deletion may delete its contents as well.

See [Getting started](Getting-Started) for the upload steps and their
illustrations.

### Uploads and temporary downloads

Repair uploads are sent in chunks and staged in private temporary storage on
Homey before the FTP transfer. FTP Client processes selected files one at a
time and shows progress. Pending Repair uploads share a `256 MiB` temporary
storage limit.

Repair downloads and FTP-file image data are temporary. They expire after
**Download Time (Seconds)**, which defaults to `60` seconds. The shared cache
for temporary downloads has a `256 MiB` budget. If it is full, wait for
existing links to expire or choose a smaller file.

The URL mode determines how these files are served: **Local** uses private
temporary storage and an HTTP link; **Local (SSL)** and **Cloud (SSL)** use
Homey's HTTPS app URL and temporary download area. Generate a link shortly
before using it and treat it as private. **Get file URL** uses Better Logic
Library's URL helper instead and is not controlled by this device's
**Download Time (Seconds)** setting.

### File icons

The Repair browser and FTP file pickers recognize common audio, video, image,
archive, document, spreadsheet, presentation, code, text, PDF, CSV, signature,
and medical-image extensions. Dedicated extension artwork takes priority
over a general category icon. Unknown extensions use a generic file icon.
Icons use the device's **URLs for icons and images in Homey** setting, which
defaults to **Local (SSL)** for new devices.

## Choosing transfer settings

- **How long files remain available:** choose **Download Time (Seconds)** long
  enough for a repair-view download or the next image action to finish. Create
  the download or image just before you need it. The separate
  [Get file URL](Flow-Actions-Get-file-URL) card uses BLL's URL helper, not
  this lifetime setting.
- **Size and frequency:** Homey holds downloaded file data in memory. Test
  with small files before large exports or frequent image loops; more or
  larger simultaneous work needs more memory and transfer time. Browser
  uploads and base64 Flow tokens are handled differently, so a successful
  browser upload does not tell you how large a Flow upload can be.
- **Storage:** fixed filenames replace files, while varying filenames grow
  an archive. For scheduled exports or camera snapshots, choose a retention
  policy on the server: decide how long to keep old files and when to delete
  them, so the archive does not fill your storage.

These choices are independent of FTP account permissions. First verify
[a small upload and download](Getting-Started#verify-your-first-file-transfer),
then change one setting at a time and repeat the relevant test.

## Connection security

A **server certificate** helps Homey check the server's identity when using
FTPS. If that check fails, first check the address and certificate rather
than turning the check off.

> [!WARNING]
> **Allow incorrect certificate** disables certificate validation. Prefer a
> valid certificate and matching hostname; use this exception only for a
> server you trust.

Use the server's configured FTP or FTPS mode. If an FTPS connection fails,
check that **Secure** matches the server configuration. If the server uses a
self-signed or otherwise untrusted certificate, **Allow incorrect
certificate** may be required.

The FTP server must be reachable from Homey. Choosing a local or cloud URL mode
controls how clients reach files served through Homey; it does not change how
Homey connects to the FTP server.

FTP Client uses FTP or FTPS, not SFTP over SSH. Plain FTP sends credentials
and data without encryption. Pairing tries certificate-verified FTPS first,
then plain FTP if the secure attempt fails; check the saved **Secure** setting
after pairing and prefer FTPS, especially for internet-hosted servers. Use a
hostname matching the server's valid certificate rather than disabling
certificate validation.

## Next steps

Once the connection passes the
[small-file transfer check](Getting-Started#verify-your-first-file-transfer),
choose a card from [FTP Connection Flowcards](FTP-Connection-Flowcards). To
archive logs without a Base64 Flow token, see
[Save a Simple (Sys) Log export](FTP-Connection-Flow-Actions-Save-Simple-Sys-Log-export).
For a failed connection, use the
[ordered troubleshooting checks](Troubleshooting#the-device-cannot-connect).
