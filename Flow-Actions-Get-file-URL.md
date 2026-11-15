# Get file URL

[FTP Connection](FTP-Connection) / [Flowcards](FTP-Connection-Flowcards) /
[Actions](FTP-Connection-Flow-Actions) / Get file URL

## Purpose

Use this card to get a link to a file on your FTP server. It downloads the file
through Homey and gives you addresses that another device or app can open.

## Arguments

| Argument | Description |
| --- | --- |
| **Device** | The FTP Connection containing the file. |
| **File** | Select an actual file using the FTP picker, not a directory. |

## Outputs

| Token | Type | Use |
| --- | --- | --- |
| **URL** | Text | Local link, for a device or app that can reach Homey on your home network. |
| **Cloud URL** | Text | Cloud link, for a device or app that needs access from outside your home network. |

## Behavior and limitations

The action downloads the file before returning its URLs. These are Homey
download links, not the server's original FTP address.

Better Logic Library provides these links. The device's **Download Time
(Seconds)** and URL mode settings do not directly configure this card's
outputs. Do not assume they have the same lifetime as repair-view downloads.
Create a fresh link just before you need it; don't use it as a permanent file address.

The receiving service must support the file format and be able to reach the
chosen address. Treat a cloud download URL as a shareable link to the file;
do not publish links to private files.

## Example

Select `track.mp3`, then connect **URL** or **Cloud URL** to a speaker app's
audio-URL action. See the [audio workflow](Examples#play-an-audio-file-on-a-speaker).

If another action uploads the file first, connect this card after that upload
finishes. [Save File from base64](Flow-Actions-Save-File-from-base64) does not
itself return a URL.
