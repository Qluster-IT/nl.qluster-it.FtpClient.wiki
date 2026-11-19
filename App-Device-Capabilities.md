# Device Capabilities integration

[Home](Home) · [JSON Handler](App-JSON-Handler)

Device Capabilities provides an Advanced Virtual Device (AVD) Camera field
that can display FTP images. This optional connection needs an image token,
not just the file's address.

## Set up and test

1. Configure an FTP Connection and verify a known image.
2. Install Device Capabilities and [create an AVD](https://github.com/Qluster-IT/nl.qluster-it.DeviceCapabilities/wiki/Getting-Started)
   with a saved Camera field.
3. Run **Get an Image Token** for the file, then pass **Image** to the AVD's
   **Set Camera Image** action.
4. Check the display before trying a collection.

[![FTP Client Flow card example: Set up and test](images/ftp-image-loop-browser.png)](images/ftp-image-loop-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*


Follow [the FTP camera walkthrough](https://github.com/Qluster-IT/nl.qluster-it.DeviceCapabilities/wiki/AVD-Camera-Fields#example-display-images-from-an-ftp-folder)
for the JSON Handler loop. A refresh URL can overwrite a Flow-supplied image;
use interval `0` when Flow updates should control it. Camera images may be
private, so limit access and retention.
