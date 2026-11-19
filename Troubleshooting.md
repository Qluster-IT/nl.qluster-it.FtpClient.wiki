# Troubleshooting

[Home](Home) / Troubleshooting

Something not working as expected? Find your problem below and try the checks
in order. After each change, check whether it helped before changing something
else. Use the
[small-file transfer test](Getting-Started#verify-your-first-file-transfer)
to separate a basic FTP problem from an integration problem.

**On this page**

- [Server not discovered](#the-ftp-server-is-not-listed-during-pairing)
- [Connection fails](#the-device-cannot-connect)
- [Browser does not load](#the-file-browser-does-not-load)
- [Upload controls or missing files](#upload-selection-has-no-confirmation-button)
- [Upload or download size limit](#temporary-transfer-storage-is-full)
- [Status and transfer alert](#ftp-status-and-transfer-alert-disagree)
- [Log export errors](#a-simple-sys-log-export-fails)
- [Unreadable saved content](#a-saved-file-is-unreadable-or-contains-unexpected-characters)
- [Overwrites or invalid filenames](#saved-images-overwrite-each-other-or-have-strange-filenames)
- [URLs and downloads](#a-file-url-or-download-cannot-be-opened)
- [Unexpected starting folder](#the-browser-starts-in-an-unexpected-folder)

## The FTP server is not listed during pairing

**Likely cause:** the server is not announcing its FTP service on your network,
or Homey cannot find that announcement.

1. Confirm the FTP service is running and accessible on the intended network.
2. For Synology, check whether Bonjour/mDNS is enabled in DSM's File Services.
3. If discovery remains unavailable, add a custom FTP Connection and enter
   the server's hostname/IP address, port, username, and password.

**Verify:** open the paired device's **Repair** view and check that a directory
listing loads. An empty directory is a valid listing; pairing alone does not
prove that the connection works.

## The device cannot connect

**Likely causes:** an incorrect address, port, login details, connection type, or
certificate configuration.

1. Check the hostname/IP address and port. Enter a hostname or IP, not a full
   URL or a folder path.
2. Verify the username and password against the FTP server. A successful login
   from your computer helps confirm the login details, but Homey must also be
   able to reach the server from its own network.
3. Check whether the service expects plain FTP or FTPS, then set **Secure**
   accordingly. **Secure** means FTPS, not SSH-based SFTP.
4. For FTPS, check that the hostname matches a valid server certificate.
   Only consider **Allow incorrect certificate** for a trusted server when
   certificate validation cannot be resolved; it disables validation.

An SSH/SFTP-only service on port `22` will not work with this app. Ask the
provider whether FTPS is available instead of disabling encryption as a
routine internet-connection workaround. See the
[community explanation](https://community.homey.app/t/70876/181).

**Verify:** reopen **Repair** and confirm the listing loads. Then upload and
download a small test file; listing permission and write permission can differ.

## The file browser does not load

**Likely causes:** Better Logic Library is not available, or the FTP connection
has failed.

1. Confirm Better Logic Library is installed and running on Homey.
2. Close and reopen the repair view after enabling it.
3. If the interface appears but cannot list files, follow
   [connection checks](#the-device-cannot-connect).

**Verify:** the browser controls and an FTP directory listing are visible.

## Upload selection has no confirmation button

**Expected behavior:** selecting files starts the upload. A progress
indicator appears, and files are transferred one at a time.

1. Open the folder context menu to choose **Upload file(s)**, including in
   an empty folder.
2. Select a small test file and wait for its progress indicator to finish.
3. Refresh the directory. If the file is missing, verify that the account can
   write to that folder and review any error shown.

[![The actual FTP device menu: choose Repair to open the file browser and reach its upload controls](images/repair-upload-browser.png)](images/repair-upload-browser.png)

*The actual FTP device menu: choose Repair to open the file browser and reach its upload controls. No file was uploaded.*

**Verify:** the uploaded file appears and its downloaded content matches.
Use the [first transfer test](Getting-Started#verify-your-first-file-transfer).

## Temporary transfer storage is full

Repair uploads are staged in chunks in private Homey temporary storage before
being sent to FTP. Pending uploads share a `256 MiB` budget. Temporary
downloads and FTP-file image data also share a `256 MiB` cache.

1. Try with a smaller file and avoid starting many large uploads at once.
2. For downloads or image links, wait for existing temporary files to expire.
   For future links, keep **Download Time (Seconds)** only as long as needed;
   a longer lifetime keeps temporary data around for longer.
3. Confirm that there is sufficient free temporary storage on Homey.

**Verify:** repeat the operation with a small file and confirm it completes.
These limits apply to temporary file data; they are not FTP server quotas.

## A saved file is unreadable or contains unexpected characters

**Likely causes:** plain text supplied to a base64 card, double encoding, or
a filename extension that does not match the content.

1. Confirm **Save File from base64** receives raw base64, not a plain sensor
   value or a `data:...;base64,` URL.
2. If the producing app already exports base64, pass that token directly
   without encoding it again.
3. For text, encode the UTF-8 bytes. For binary data, preserve the bytes before
   encoding; treating them as a text response can corrupt the file.
4. Choose a matching filename extension. Renaming a file does not convert it.

**Verify:** run the [minimal text example](Examples#first-test-without-a-script):
`MjA=` saved as `temperature.txt` must download as exactly `20`.
Then try your own file in the app you want to use to open it.

For an HTTP `413` error, reduce the export size and identify the action or
request that fails. Browser uploads are split into parts; this does not
guarantee identical limits for a large Flow token from another app.

## FTP status and transfer alert disagree

**Expected behavior:** **FTP status** checks whether Homey can connect and
list the configured root. **Transfer error** latches when an upload or
download fails and stays active until cleared. A failed transfer does not
necessarily mean the server is unavailable.

1. Run **Check FTP connection now** to check the server and root.
2. If FTP is Ready but the transfer alert is Yes, inspect the failed action's
   inputs, folder permissions, and **A transfer failed** tokens.
3. After resolving the issue, run **Clear transfer error**.

**Verify:** FTP status reflects a successful connection check, and the alert
returns to No only after it has been explicitly cleared.

## A Simple (Sys) Log export fails

**Likely causes:** Simple (Sys) Log or Better Logic Library is not running,
the export could not be prepared, or the destination is invalid or unwritable.

1. Confirm that both apps are installed and running on Homey.
2. Try CSV or JSON with a writable folder and a filename with the matching
   extension.
3. Verify that the FTP Connection is Ready and its account can write to the
   selected directory.
4. Connect the action's error output to a notification or logging step; do
   not include credentials or private data in that message.

**Verify:** run the streamed export action once and open the downloaded file.
If the export needs diagnosis, confirm that Simple (Sys) Log can prepare the
same format before testing FTP again.

## Saved images overwrite each other or have strange filenames

**Likely causes:** a fixed destination name, incomplete filename, or date
punctuation rejected by the server's filesystem.

1. Supply the full destination filename, including the appropriate extension.
2. Use a varying filename when retaining successive files. Fixed names
   deliberately replace the previous file.
3. Choose a filesystem-safe date pattern or timestamp; some formats contain
   slashes or colons. See [BLL coding](BLL-Coding).
4. If a later card retrieves the saved file, reuse the same resolved filename
   rather than evaluating a new timestamp.

**Verify:** run two saves at different times, then check that two distinct
files exist and both open correctly when using the archive pattern.

## A file URL or download cannot be opened

**Likely causes:** the device opening the link cannot reach Homey, the temporary
file is no longer available, or the receiving app cannot use that link or format.

1. Identify the URL's source. For repair downloads, select a device URL mode
   reachable from the device opening the link. For **Get file URL**, use its **URL** or
   **Cloud URL** token; the device mode does not select these outputs.
2. Away from home, choose **Cloud (SSL)** for repair downloads or try
   **Cloud URL** from the Flow card. If repair icons also fail remotely,
   choose Cloud (SSL) for their setting.
3. **Advanced network check:** for local HTTPS, check that the device can find
   and connect to Homey using its local network name. Your router's
   **DNS-rebinding protection** may block this connection. Follow Homey's
   local-connection guidance rather than turning that protection off globally.
4. Generate a fresh URL or image token and use it promptly. For repair downloads
   and FTP-file images, increase **Download Time (Seconds)** if needed.
   For the app-level HTTP image card, adjust **Available duration** instead.

**Verify:** open the fresh link on the network used by your speaker, device,
or receiving app, then test it there. A phone opening the file does not prove that a
speaker or another device can reach the same address or decode the format.

## The browser starts in an unexpected folder

**Cause:** the device's **Work (Default) Directory** is the browser root.
An empty setting uses the FTP account's server root.

1. Check **Work (Default) Directory** in device settings and confirm it names
   an accessible, listable folder.
2. If the setting is empty, check the FTP account's home directory and folder
   permissions on the server.
3. Reopen Repair. In Flows, choose a folder relative to the configured root;
   do not include the root a second time unless reusing a saved picker value.

**Verify:** reopen **Repair** and confirm that the expected folders are
accessible from the root. Paths above that root are intentionally rejected.
