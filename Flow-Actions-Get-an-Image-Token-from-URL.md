# Get an Image Token from URL

[Flows](Flows) / [Actions](Flow-Actions) / Get an Image Token from URL

## Purpose

Creates an Image token from an HTTP or HTTPS image address. This app-level
card does not require an FTP Connection device.

## Arguments

| Argument | Description |
| --- | --- |
| **URL** | Direct HTTP/HTTPS address of the image. Supports [BLL expressions](BLL-Coding). |
| **Available duration** | Seconds to keep the token registered. Default: `60`; minimum: `0`. Use `0` to keep it until FTP Client restarts. |

## Output

**Image** is an image token, not a text URL. Pass it to a subsequent action
that accepts images.

## Behavior and limitations

The image is fetched when its stream is requested by a consumer. The source
must remain reachable when that happens. Use a direct image address, not a
webpage containing an image; the current URL helper does not follow redirects.

Set the duration long enough for the consuming action to finish. A value of
`0` does not preserve the token across an app restart.

## Example

Provide a direct image URL, set the availability to `60` seconds, and pass
**Image** to a compatible notification or image-display action.

![URL-to-image action with its Image output token](images/image-url-action.png)

*Historical [developer screenshot](https://community.homey.app/t/70876/74),
in Dutch. The purple **Image** output feeds the consuming action. It uses
30 seconds, while the example above uses 60 seconds.*

For an FTP-hosted image, use [Get an Image Token](Flow-Actions-Get-an-Image-Token)
instead. See [Examples](Examples) for complete workflows.
