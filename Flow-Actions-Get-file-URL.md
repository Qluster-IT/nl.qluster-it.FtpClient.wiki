# Get file URL

[FTP Connection](FTP-Connection) / [Flowcards](FTP-Connection-Flowcards) /
[Actions](FTP-Connection-Flow-Actions) / Get file URL

## Purpose

Downloads a selected FTP file and makes it available through Homey, returning
addresses that another device or service can open.

## Arguments

| Argument | Description |
| --- | --- |
| **Device** | The FTP Connection containing the file. |
| **File** | Select an actual file using the FTP picker, not a directory. |

## Outputs

| Token | Type | Use |
| --- | --- | --- |
| **URL** | Text | Local address, for a consumer that can reach Homey on the local network. |
| **Cloud URL** | Text | Cloud address, for a consumer that needs remote access. |

## Behavior and limitations

The action downloads the file before returning its URLs. These are Homey
download links, not the server's original FTP address.

Better Logic Library provides these links. The device's **Download Time
(Seconds)** and URL mode settings do not directly configure this card's
outputs. Do not assume they have the same lifetime as repair-view downloads.
Generate links just before use rather than treating them as permanent hosting.

The receiving service must support the file format and be able to reach the
chosen address. Treat a cloud download URL as a shareable link to the file;
do not publish links to private files.

## Example

Select `track.mp3`, then connect **URL** or **Cloud URL** to a speaker app's
audio-URL action. See the [audio workflow](Examples#play-an-audio-file-on-a-speaker).

If another action uploads the file first, connect this card after that upload
finishes. [Save File from base64](Flow-Actions-Save-File-from-base64) does not
itself return a URL.
