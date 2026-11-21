# HTTP/FTP Server integration

[Home](Home) · [FTP Connection](FTP-Connection)

FTP Client checks for a local FTP service associated with HTTP/FTP Server
during pairing. The optional shortcut helps select an existing server;
FTP Client does not install or configure the server app.

## Set up and test

1. Configure the server app's FTP service and a suitable test location.
2. Add an [FTP Connection](FTP-Connection#pairing).
3. Select **HTTP/FTP Server** if discovered, then verify the connection settings.
4. Test [one upload and download](Getting-Started#verify-your-first-file-transfer).

[![The actual FTP Client pairing form, with an example hostname](images/server-connection-browser.png)](images/server-connection-browser.png)

*For a custom connection, enter the server address and FTP port.*

The current discovery probe uses Homey's local address and FTP port `2100`.
A successful probe identifies a responding FTP service, not necessarily the
app that owns it. Use a custom connection if its address or port differs.
Check login requirements, write permissions and [connection security](FTP-Connection#connection-security);
do not open an internet-facing port simply to reproduce a local example.
