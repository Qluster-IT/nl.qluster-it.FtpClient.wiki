# BLL coding

[Home](Home) / [Flows](Flows) / BLL coding

FTP Client supports Better Logic Library expressions in these text fields:

- **URL** in **Get an Image Token from URL**.
- **Path / Filename** in **Get an Image Token**, **Save Image Token**, and
  **Save File from base64**.

The FTP file/directory pickers and the base64 **File** content are not passed
through the BLL decoder. Use a supported filename field for expressions,
not the base64 payload field.

If you are new to BLL expressions, start with
[BLL's dynamic-text tutorial](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/Getting-Started#try-dynamic-text),
then apply the same syntax only in FTP Client's supported fields.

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

For formatted filenames, use BLL's
[FTP filename examples](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/App-FTP-Client#two-filename-styles-from-the-ftp-topic).
Its [date reference](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/BLL-Date)
documents current format codes, locale, and time-zone behavior.

Choose a filesystem-safe pattern and include enough date/time detail to
distinguish repeated saves. Older named formats in the
[original forum example](https://community.homey.app/t/70876/106) may produce
punctuation unsuitable for filenames.

## Next steps

Try the [fixed-name camera example](Examples#save-a-camera-snapshot-to-a-nas)
first, then use its [archive filename](Examples#keep-successive-snapshots)
when you want to retain successive images.
