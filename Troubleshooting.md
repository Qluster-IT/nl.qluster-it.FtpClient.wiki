# Troubleshooting

## The FTP server is not listed during pairing

Discovery only finds servers that advertise themselves on the local network.
Choose a custom FTP Connection and enter the server's hostname or IP address
and port. Confirm that the server is running and reachable from Homey.

For Synology, check whether Bonjour/mDNS is enabled in DSM's File Services
settings. Discovery is optional; you can use a custom connection instead.

## The device cannot connect

- Check the hostname/IP address and port in the device settings.

## Upload selection has no confirmation button

Choosing files starts the upload automatically. Wait for the loading overlay
to finish and refresh the directory. If nothing appears, verify the FTP
account's write permissions and FTP/FTPS settings. The browser's upload
command is available from the folder context menu, including in empty folders.

## A saved file is unreadable or contains unexpected characters

**Save File from base64** decodes its input as base64. Plain text or a sensor
number is not a valid substitute. Convert text to base64 first, or use an
export token that already contains base64. See [Examples](Examples).

For large exports, an HTTP `413` response indicates a request-size limit.
Try a smaller export and identify which action fails. Browser uploads are
split into request parts; that does not guarantee the same limits for a
large Flow token supplied by another app.

## Saved images overwrite each other or have strange filenames

The filename field is the complete destination filename, including its
extension. A fixed name replaces the previous file. Use a timestamp or
another varying value to preserve history.

Some date/time formats contain slashes or colons that the server's filesystem
does not accept. See [BLL coding](BLL-Coding) for a timestamp-based filename.
- Verify the username and password with the FTP server.
- Check whether the server expects plain FTP or FTPS and set **Secure**
  accordingly.
- If FTPS uses a certificate Homey cannot validate, check the certificate
  configuration. Only use **Allow incorrect certificate** for a server you
  trust.

**Secure** means FTPS, not SFTP. An SSH/SFTP-only service on port `22` will
not work with this app. Ask the server provider whether FTPS is available.
Do not disable encryption as a routine workaround for an internet connection.

For a hostname/certificate mismatch, prefer a hostname that matches the
certificate and resolves to a reachable server address. The
[community discussion](https://community.homey.app/t/70876/181) confirms the
difference between SFTP and FTPS.

## The file browser does not load

The repair view uses resources supplied by the Better Logic Library app.
Install and enable Better Logic Library on Homey, then reopen the repair view.
Also check that the FTP Connection device can connect to the server.

## A file URL or download cannot be opened

The device's URL settings determine whether FTP Client uses local HTTP, local
HTTPS, or Homey cloud HTTPS. Choose a mode that the client opening the URL can
reach. A local URL is not reachable from outside the local network.

For downloads from the repair view while away from home, select
**Cloud (SSL)** in the device's download URL setting. If icons fail too,
change their URL setting to Cloud (SSL). For **Get file URL**, try the
returned **Cloud URL** token instead of the local **URL**.

If local HTTPS fails, check that the Homey local hostname resolves correctly
on the client's network. Router DNS-rebinding protection can interfere;
follow Homey's local connection guidance rather than disabling protection
for all domains.

Repair-view file downloads and image tokens generated from FTP files use
temporary data. If the file is no longer available, download it or generate the
image token again, or increase **Download Time (Seconds)** in the device
settings.

## The browser starts in an unexpected folder

The FTP account's home directory is determined by the FTP server. Although the
device settings include **Work (Default) Directory**, the current app version
does not apply that setting.
