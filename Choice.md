## Properties

| Property    | Type     | Optional | Description                                                                      |
|-------------|----------|----------|----------------------------------------------------------------------------------|
| name        | string   |          | The name of the choice. Will be displayed in the page.                           |
| destination | Page     |          | The page to which the menu will go if this choice is selected.                   |
| onChoose    | function | ✔        | A function to be executed if this choice is selected. Gets no argument. Returns success (true/false).|

***

### onChoose()

Returns true or false depending if it succeeded.

**Returns:** boolean