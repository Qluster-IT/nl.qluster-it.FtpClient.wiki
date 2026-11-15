# BLL coding

FTP Client supports Better Logic Library expressions in these text fields:

- **URL** in **Get an Image Token from URL**.
- **Path / Filename** in **Get an Image Token**, **Save Image Token**, and
  **Save File from base64**.

The FTP file/directory pickers and the base64 **File** content are not passed
through the BLL decoder. Use a supported filename field for expressions,
not the base64 payload field.

## Expression syntax

Wrap an expression in `{[ ... ]}`. The surrounding text remains part of the
value. For example, this filename adds the current millisecond timestamp:

```text
doorbell-{[ Date.now() ]}.jpg
```

Use this in **Save Image Token** with your chosen destination directory.
Unlike a fixed `doorbell.jpg`, it normally produces a different filename for
each run. For multiple saves in the same millisecond, add another distinguishing
value to avoid collisions.

## Human-readable dates

BLL also provides `date(format, date?, locale?, timeZone?)` for formatted dates.
The [BLL user guide](https://community.homey.app/t/71876/3) explains formatting
and locale/time-zone behavior.

Choose a filesystem-safe format: avoid `/`, `:`, and other characters your
FTP server or filesystem rejects. A date without a time can cause repeated
saves on the same day to overwrite each other.

The [FTP Client BLL examples](https://community.homey.app/t/70876/106) show the
feature in use. Verify the chosen format with your installed BLL version;
older named date formats may contain punctuation unsuitable for filenames.
