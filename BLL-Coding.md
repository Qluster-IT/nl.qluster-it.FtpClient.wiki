# BLL coding

[Home](Home) / [Flows](Flows) / BLL coding

**Advanced guide:** you don't need coding to browse files or use the fixed
filenames in the examples. This page shows how to change filenames or image
addresses automatically with Better Logic Library (BLL).

An **expression** is a small piece of code that BLL turns into a value, such
as the current time. FTP Client supports these expressions in the fields below.

- **URL** in **Get an Image Token from URL**.
- **Path / Filename** in **Get an Image Token**, **Save Image Token**, and
  **Save File from base64**, and **Save file from URL**.

The FTP file/folder selectors and the base64 **File** content do not evaluate
these expressions. Put filename expressions in a supported filename field,
not in the **File** field that holds the file contents.

If you are new to BLL expressions, start with
[BLL's dynamic-text tutorial](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/Getting-Started#try-dynamic-text),
then apply the same syntax only in FTP Client's supported fields.

## Expression syntax

Wrap an expression in `{[ ... ]}`. The surrounding text remains part of the
value. For example, this filename adds the current time as a number:

```text
doorbell-{[ Date.now() ]}.jpg
```

Use this in **Save Image Token** with your chosen destination directory.
Unlike a fixed `doorbell.jpg`, it normally produces a different filename for
each run. `Date.now()` returns milliseconds since 1 January 1970. If two saves
happen in the same millisecond (one-thousandth of a second), add another
distinguishing value so they do not use the same name.

[![FTP Client Flow card example: Expression syntax](images/dynamic-filename-browser.png)](images/dynamic-filename-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*


## Human-readable dates

For formatted filenames, use BLL's
[FTP filename examples](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/App-FTP-Client#use-a-shared-format-in-the-filename).
Its [date reference](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/BLL-Date)
documents current format codes, locale, and time-zone behavior.

Choose a filesystem-safe pattern and include enough date/time detail to
distinguish repeated saves. Older named formats in the
[original forum example](https://community.homey.app/t/70876/106) may produce
punctuation unsuitable for filenames.

## Other uses of BLL

BLL also helps provide FTP Client's image and URL helpers. Check the
[FTP Connection action references](FTP-Connection-Flow-Actions) for each
card's requirements before building an image or URL Flow.

The separate [BLL-to-FTP guide](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/App-FTP-Client)
also explains how to save a BLL variable export with FTP Client. This passes
file contents between the apps; it does not enable expressions in the
base64 **File** field.

## Next steps

Try the [fixed-name camera example](Examples#save-a-camera-snapshot-to-a-nas)
first, then use its [archive filename](Examples#keep-successive-snapshots)
when you want to retain successive images.
