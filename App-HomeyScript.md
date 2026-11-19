# HomeyScript integration

[Home](Home) · [Examples](Examples)

HomeyScript can optionally prepare text or HTML for FTP Client to save.
The save action expects base64 file data, not plain text.

## Set up and test

1. Install [HomeyScript](https://homey.app/a/com.athom.homeyscript/) and verify
   a writable FTP directory.
2. Follow [Generate content with HomeyScript](Examples#generate-content-with-homeyscript)
   using its small HTML example.
3. Connect the script's returned text token to **Save File from base64**'s
   **File** field after the script succeeds.
4. Save as `index.html`, download it and check the sample content.

[![FTP Client Flow card example: Set up and test](images/homeyscript-html-file-browser.png)](images/homeyscript-html-file-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*


The example converts UTF-8 bytes with `Buffer.from(text, 'utf8').toString('base64')`.
Do not repeat that encoding on data another app already exported as base64.
Saving HTML does not configure a web server, and reusing a filename replaces
the existing file.
