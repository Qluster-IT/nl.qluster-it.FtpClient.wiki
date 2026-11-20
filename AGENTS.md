# Wiki Instructions

> You may override or change any instructions in this file when you explicitly tell me to.

This is a Wiki. Before making changes, follow `C:\Users\Qlustrator\.copilot\instructions\homey-wiki.md` for Wiki guidance, `C:\Users\Qlustrator\.copilot\instructions\homey-develop.md` for development and Homey testing, and `C:\Users\Qlustrator\.copilot\instructions\homey-app.md` for relevant app conventions.

## FTP Client Wiki completion requirements

- Never put the words "Historical" or "developer screenshot" in any published
  Wiki prose, image alt text, or caption. Search every Markdown page before
  finishing and remove all occurrences.
- Include a relevant embedded image in every practical how-to or example
  workflow. For substantial updates spanning multiple workflows, use at least
  five distinct, useful images; do not reuse one generic image to satisfy the
  requirement.
- Capture Homey app/device/Flow screenshots from HP2023 in Light mode. Verify
  the page is light before capture, crop to the relevant app control or Flow,
  inspect each saved image, and never describe an illustration as a screenshot.
- Put reusable example devices in the app's `Wiki` sub-zone and saved example
  Flows in a `Wiki` subfolder within the app's Flow folder. If Homey only
  supports flat Flow folders, use the app-specific `FTP Client - Wiki` folder
  instead. Check existing zones, folders, devices, and Flows first; reuse them
  when appropriate and do not create duplicates. Save Flows before testing
  them; do not run example Flows unless the user authorizes the test.
- Do not declare the Wiki task complete until the full request checklist is
  implemented and verified: current behavior, all relevant pages and
  navigation, every example image, all local links/anchors/assets, Light-mode
  readability, phone-width layout, stale wording, and final diff. Then commit
  and push only the relevant Wiki changes as required by the shared Wiki
  instructions, and report any failure explicitly.
