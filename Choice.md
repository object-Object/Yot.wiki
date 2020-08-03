## Properties

| Property    | Type     | Optional | Description                                                                      |
|-------------|----------|----------|----------------------------------------------------------------------------------|
| name        | string   |          | The name of the choice. Will be displayed in the page.                           |
|value|string|✔|The value of the choice. If supplied, will be put in brackets after the name.|
| destination | [[Page]]     | ✔         | The page to which the menu will go if this choice is selected. Either this or `onChoose` must be supplied, but not both.|

## Methods

### onChoose(menu, lang)

| Property | Type |
|-|-|
| menu | [[Menu]] |
| lang | lang table |

A function to be executed if this choice is selected. Either this or `destination` must be supplied, but not both.

**Returns:** [[Page]]