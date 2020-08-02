## Properties

| Parameter | Type | Optional | Description |
|-|-|-|-|
| title | string |  | Title of the page's embed. |
| description | string | ✔ | A text description to go above the choices. |
| choices | table | ✔ | Table of up to 9 Choice objects. If not included, it will be added automatically. The Exit and Back choices will always be automatically added as the first two choices. |
| parent | Page |  | The parent of this page (the page that the back button should link to). |
| basePage | Page |  | The start page of this menu; the root page. |
| isPrompt | boolean | ✔ | If this is `true`, the menu will wait for a message from the user who opened the page, then pass that message to `onPrompt`. |
| onPrompt | function | ✔ | Called when a message is received from the user who opened the page. Only use if `isPrompt` is true. |
|destination|Page|✔|The page to which the menu will go when a prompt response is received. Only use if `isPrompt` is true. |

***

### onPrompt(message)

| Parameter | Type | Description |
|-|-|-|
| message | Message | Message object from the prompt. |

Returns true or false depending if it succeeded.

**Returns:** boolean