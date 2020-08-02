## Properties

| Property    | Type     | Optional | Description                                                                      |
|-------------|----------|----------|----------------------------------------------------------------------------------|
| name        | string   |          | The name of the choice. Will be displayed in the page.                           |
| destination | Page     | ✔        | The page to which the menu will go if this choice is selected.                   |
| onChoose    | function | ✔        | A function to be executed if this choice is selected. Must return true or false. |

Exactly one of `destination` or `onChoose` must be included.

***

### onChoose()

Returns true or false depending if it succeeded.

**Returns:** boolean