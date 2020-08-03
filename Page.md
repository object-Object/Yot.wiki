This page details how to properly create a Page object using `rm.Page()`.

## Properties

| Property | Type | Optional | Description |
|-|-|-|-|
| title | string |  | Title of the page's embed. |
| description | string | ✔ | A text description to go above the choices. |
| choices | table | ✔ | Table of up to 9 [[Choice]] objects. |
| isPrompt | boolean | ✔ | If this is `true`, the menu will wait for a message from the user who opened the page, then pass that message to `onPrompt`. The back button will go to the page before a prompt, not the prompt. |

## Methods

### onPrompt(self, menu, lang, message)

| Parameter | Type |
|-|-|
| self | [[Page]] |
| menu | [[Menu]] |
| lang | lang table |
| message | Message |

Called when a message is received from the user who opened the page. Must be provided if `isPrompt` is true. Returns the next page to go to, or `true` to go back to the previous page.

**Returns:** [[Page]]
