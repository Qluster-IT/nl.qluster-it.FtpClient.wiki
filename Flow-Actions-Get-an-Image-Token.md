# Get an Image Token

[FTP Connection](FTP-Connection) / [Flowcards](FTP-Connection-Flowcards) /
[Actions](FTP-Connection-Flow-Actions) / Get an Image Token

## Purpose

Downloads an FTP image and returns an Image token for another Flow action.

## Arguments

| Argument | Description |
| --- | --- |
| **Device** | The FTP Connection containing the image. |
| **Image** | Select an image file or a directory using the FTP picker. Optional when a filename/path is supplied. |
| **Filename / Path** | Filename relative to the selected directory, or a full FTP path if no picker item is selected. Supports [BLL expressions](BLL-Coding). |

## Output

**Image** is an image token for actions that accept images, not a text URL.

## Behavior and limitations

Selecting a specific file uses that file's path. Selecting a directory and
supplying a filename combines the directory and filename. At least an image
selection or a path is needed; do not leave both empty.

When resolving a directory/path through a listing, the app takes the first
returned entry. This is not a reliable way to choose the latest image or to
filter out non-images. Select a specific known image for predictable results.

Temporary FTP-file image data uses the device's **Download Time (Seconds)**
setting. Choose a duration long enough for the consumer, and generate the
image again if its temporary data is no longer available.

## Example

Select the `photos` directory, enter `front.jpg` in the filename field, and
pass **Image** to a compatible display or notification action.

For dynamic filenames, pass the same filename value used when saving the
image; evaluating a timestamp again would select a different filename.
See [BLL coding](BLL-Coding) and [Examples](Examples).

For an HTTP/HTTPS source instead of FTP, use
[Get an Image Token from URL](Flow-Actions-Get-an-Image-Token-from-URL).
