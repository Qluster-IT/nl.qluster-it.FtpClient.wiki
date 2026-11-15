# Flows

FTP Client provides six **action** cards. Start your Flow with a trigger
from Homey or another app.

## App flowcards

- [Actions](Flow-Actions) — retrieve an image from an HTTP/HTTPS URL.

## Device flowcards

- [FTP Connection Flowcards](FTP-Connection-Flowcards) — device-specific actions for
  listing, downloading, and saving FTP files, with a dedicated page per card.

## Related guides

- [Examples](Examples) — camera snapshots, media playback, and file exports.
- [BLL coding](BLL-Coding) — dynamic filenames and supported expression fields.

Cards returning image or text tokens can pass those outputs to subsequent
actions in Advanced Flow. Connect the actions in sequence when a later card
depends on an earlier upload or download finishing.
