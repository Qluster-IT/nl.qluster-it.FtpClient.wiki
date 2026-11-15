# Get an Image Token from URL

[Flows](Flows) / [Actions](Flow-Actions) / Get an Image Token from URL

## Purpose

Use this card when you have a picture's web address and want to pass the image
to another Flow action. It accepts HTTP or HTTPS image links and does not
require an FTP Connection device.

## Arguments

| Argument | Description |
| --- | --- |
| **URL** | Direct HTTP/HTTPS address of the image. Supports [BLL expressions](BLL-Coding). |
| **Available duration** | How many seconds to keep the Image token available. Default: `60`; minimum: `0`. Use `0` to keep it until FTP Client restarts. |

## Output

The **Image** token lets the next action use the picture. Pass it to an action
that accepts images, not to a field expecting a text link.

## Behavior and limitations

Homey reads the picture when the next action uses the Image token, not when
this card first runs. The image address must still be available at that time.
Use a link to the image itself, not a web page containing it. The URL helper
does not follow redirects; if an address sends you to a different address,
use the final direct image link.

Set the duration long enough for the next action to finish. A value of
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
