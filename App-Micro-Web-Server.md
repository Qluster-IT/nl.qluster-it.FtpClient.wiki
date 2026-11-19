# Micro Web Server integration

[Home](Home) · [FTP Connection](FTP-Connection)

FTP Client checks for a local FTP service associated with Micro Web Server
during pairing. This optional discovery shortcut is not required for using
an ordinary FTP server.

## Set up and test

1. Configure Micro Web Server's FTP service according to that app's own
   instructions. Do not expose it to the internet just to test pairing.
2. Add an [FTP Connection](FTP-Connection#pairing).
3. Select the discovered **Micro Web Server** entry if it appears.
4. Verify the connection settings and perform
   [a small upload/download](Getting-Started#verify-your-first-file-transfer).

[![The actual FTP Client pairing form, with an example hostname](images/server-connection-browser.png)](images/server-connection-browser.png)

*The actual FTP Client pairing form, with an example hostname. Enter the companion server address and FTP port here after setting up that server as described; no connection was submitted.*


The current discovery probe uses Homey's local address and FTP port `5081`.
A successful FTP probe does not prove which app owns that service. If the
service uses another address or port, add a custom FTP Connection instead.
Check the server's permissions and security before saving important files.
