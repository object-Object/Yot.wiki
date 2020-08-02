## Object types

### Menu

| Parameter | Type   | Optional | Description                                                                                                                                       |
|-----------|--------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| startPage | Page   |          | The page that should be shown first, when the menu is first sent. `startPage.parent` and `startPage.basePage` should both refer to `startPage`.        |
| timeout   | number | ✔        | The amount of time in seconds that must pass after an interaction before the menu will remove its reactions and stop responding. Defaults to 120. |

***

### Page

| Parameter   | Type   | Optional | Description                                                                                                                                                      |
|-------------|--------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| title       | string |          | Title of the page's embed.                                                                                                                                       |
| description | string | ✔        | A text description to go above the choices.                                                                                                                      |
| choices     | table  | ✔        | Table of up to 9 Choice objects. If not included, it will be added automatically. The Exit and Back choices will always be automatically added as the first two choices. |
| parent      | Page   |          | The parent of this page (the page that the back button should link to).                                                                                          |
| basePage    | Page   |          | The start page of this menu; the root page.                                                                                                                      

***

### Choice

| Parameter   | Type     | Optional | Description                                                                      |
|-------------|----------|----------|----------------------------------------------------------------------------------|
| name        | string   |          | The name of the choice. Will be displayed in the page.                           |
| destination | Page     | ✔        | The page to which the menu will go if this choice is selected.                   |
| onChoose    | function | ✔        | A function to be executed if this choice is selected. Must return true or false. |

One of `destination` or `onChoose` must be included.

***