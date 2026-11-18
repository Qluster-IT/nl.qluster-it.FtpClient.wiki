# Music Url Converter integration

[Home](Home) · [Examples](Examples)

Music Url Converter can optionally play an FTP file on Homey's supported
speaker. FTP Client supplies the file address; the converter downloads and
plays it.

## Set up and test

1. Verify an [FTP Connection](Getting-Started) and upload a short supported sound.
2. Make [Music Url Converter's first sound](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Getting-Started#play-your-first-sound)
   work.
3. Follow [Play the file on Homey's own speaker](Examples#play-the-file-on-homeys-own-speaker).
4. Connect **Get file URL**'s **URL** or **Cloud URL** to **Play URL**'s URL
   field after the URL action succeeds.

[![Illustration of Get file URL connected to Music Url Converter and Homey's speaker](images/music-url-converter.svg)](images/music-url-converter.svg)

*Flow illustration, not a Homey screen. Use an address the speaker can reach.*

Choose the address Homey can reach and check the actual response's
[format and size](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Formats-and-Limits).
Generate temporary URLs just before use. Neither uploading a file nor a
split-MP3 action completing proves the whole sound finished.
