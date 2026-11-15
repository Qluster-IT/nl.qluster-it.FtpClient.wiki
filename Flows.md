# Flows

FTP Client provides six **action** cards. It has no trigger or condition
cards of its own; start your Flow with a trigger from Homey or another app.

- [App-level Actions](Flow-Actions) — retrieve an image from an HTTP/HTTPS URL.
- [FTP Connection Flows](FTP-Connection-Flows) — device-specific actions for
  listing, downloading, and saving FTP files, with a dedicated page per card.
- [Examples](Examples) — camera snapshots, media playback, and file exports.
- [BLL coding](BLL-Coding) — dynamic filenames and supported expression fields.

Cards returning image or text tokens can pass those outputs to subsequent
actions in Advanced Flow. Connect the actions in sequence when a later card
depends on an earlier upload or download finishing.
