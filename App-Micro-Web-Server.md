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

[![Illustration of enabling Micro Web Server FTP, pairing the discovered device, and testing a transfer](images/micro-web-server-setup.svg)](images/micro-web-server-setup.svg)

*Setup illustration, not a Homey screen. Keep the FTP service on the local
network.*

The current discovery probe uses Homey's local address and FTP port `5081`.
A successful FTP probe does not prove which app owns that service. If the
service uses another address or port, add a custom FTP Connection instead.
Check the server's permissions and security before saving important files.
