# Troubleshooting

## The FTP server is not listed during pairing

Discovery only finds servers that advertise themselves on the local network.
Choose a custom FTP Connection and enter the server's hostname or IP address
and port. Confirm that the server is running and reachable from Homey.

## The device cannot connect

- Check the hostname/IP address and port in the device settings.
- Verify the username and password with the FTP server.
- Check whether the server expects plain FTP or FTPS and set **Secure**
  accordingly.
- If FTPS uses a certificate Homey cannot validate, check the certificate
  configuration. Only use **Allow incorrect certificate** for a server you
  trust.

## The file browser does not load

The repair view uses resources supplied by the Better Logic Library app.
Install and enable Better Logic Library on Homey, then reopen the repair view.
Also check that the FTP Connection device can connect to the server.

## A file URL or download cannot be opened

The device's URL settings determine whether FTP Client uses local HTTP, local
HTTPS, or Homey cloud HTTPS. Choose a mode that the client opening the URL can
reach. A local URL is not reachable from outside the local network.

Repair-view file downloads and image tokens generated from FTP files use
temporary data. If the file is no longer available, download it or generate the
image token again, or increase **Download Time (Seconds)** in the device
settings.

## The browser starts in an unexpected folder

The FTP account's home directory is determined by the FTP server. Although the
device settings include **Work (Default) Directory**, the current app version
does not apply that setting.
