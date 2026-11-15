# Flow actions

FTP Client provides action cards only; it has no Flow trigger or condition
cards.

For complete workflows, see [Examples](Examples). See [BLL coding](BLL-Coding)
for expressions in supported URL and filename fields.

## Get an Image Token from URL

Fetches an image from an HTTP or HTTPS URL and returns it as an **Image** token.
The URL field supports Better Logic Library expressions.

| Argument | Description |
| --- | --- |
| **URL** | HTTP or HTTPS address of the image. |
| **Available duration** | Number of seconds to keep the image token available. The default is `60`. Set to `0` to keep it until FTP Client is restarted. |

Use this app-level card when the image is not stored on an FTP server.

## Get file URL

Downloads a selected file from an FTP Connection and returns **URL** and
**Cloud URL** text tokens. Choose the connection device and select a file with
the file picker. Use the returned URL that is reachable from the service or
device that will consume it.

## Get files (JSON)

Lists files in a selected directory on an FTP Connection and returns them in
the **Files (JSON)** string token. The result is a JSON array of file paths,
not file objects. The listing is not recursive.

The picker can also return folder navigation entries; the current
implementation does not explicitly filter every directory entry from the
result. If you are processing images, check each returned path rather than
assuming it identifies an image file.

For example, the output may look like:

```json
["track.mp3", "cover.jpg"]
```

The exact paths depend on the directory selected and the names returned by the
FTP server.

## Get an Image Token

Downloads an image from an FTP Connection and returns it as an **Image** token.
Select an image in **Image**, or select a directory and provide a path to the
image. Path fields marked as supporting Better Logic Library accept its
expressions.

If you provide a directory rather than a specific image, the app uses the first
file in that directory listing. Select the image itself when you need a
specific file. Temporary data for FTP-file image tokens is controlled by the
device's **Download Time (Seconds)** setting.

## Save File from base64

Decodes the **File** text value from base64 and uploads the bytes to the chosen
FTP Connection.

Choose a destination directory and provide the destination filename in
**Path**. Alternatively, enter a full FTP path, including the filename, in
**Path**. The parent directory is created if needed. The **File** argument is
the base64 content, not the filename. Use raw base64 content, not a
`data:...;base64,` URL. The file is replaced if it already exists; this
action does not append data or return a file URL.

## Save Image Token

Uploads an image supplied by an **Image** token to the selected FTP
Connection. Choose a destination directory and enter a filename in **Path**, or
provide a full FTP path, including the filename. The parent directory is
created if needed. Use a varying filename if you want to keep previous images
instead of replacing the same file. This action does not return a file URL.
