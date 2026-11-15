# Get files (JSON)

[FTP Connection](FTP-Connection) / [Flowcards](FTP-Connection-Flowcards) /
[Actions](FTP-Connection-Flow-Actions) / Get files (JSON)

## Purpose

Lists paths from a selected FTP directory so another app or script can process
them.

## Arguments

| Argument | Description |
| --- | --- |
| **Device** | The FTP Connection to browse. |
| **Directory** | Select the directory to list with the FTP picker. |

## Output

**Files (JSON)** is a text token containing a JSON array of path strings,
not file metadata objects. For example:

```json
["photos/front.jpg", "photos/back.jpg"]
```

The exact paths depend on the selected directory and the server's listing.

## Behavior and limitations

The listing is not recursive. The current implementation does not filter
directories out of this result, so paths can identify folders as well as
files. It does not provide an image-only filter or metadata indicating which
entries are images. Validate the entries before using them as image paths.

Parse the JSON or loop over its items; do not pass the complete JSON string
into a filename field.

## Example

Select a folder of known images and pass **Files (JSON)** to JSON Handler's
collection loop. Process each image path using
[Get an Image Token](Flow-Actions-Get-an-Image-Token). Do not prepend the
selected directory again if the returned path already includes it.

See the [multi-image workflow](Examples#process-several-ftp-images) and the
developer's [community example](https://community.homey.app/t/70876/62).
