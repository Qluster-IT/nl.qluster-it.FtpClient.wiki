# JSON Handler integration

[Home](Home) · [Device Capabilities](App-Device-Capabilities)

JSON Handler can optionally loop through FTP Client's JSON file list. It
handles the collection; FTP Client still retrieves each file.

## Set up and test

1. Verify a small FTP folder and install
   [JSON Handler](https://github.com/Qluster-IT/nl.qluster-it.JsonHandler/wiki/Getting-Started).
2. Follow [Process several FTP images](Examples#process-several-ftp-images).
3. Pass **Files (JSON)** from **Get files (JSON)** to the loop starter's
   **Collection** field.
4. Use the same loop name in its receiver. Pass **Item as text** to the FTP
   image action's path field.
5. Test with a few known image files before adding an AVD display or timing.

[![FTP Client Flow card example: Set up and test](images/ftp-image-loop-browser.png)](images/ftp-image-loop-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

The item already contains the path; do not prepend the directory again.
Listings can contain folders and non-image files. Looping does not make
an unsupported file into an image.
