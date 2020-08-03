This page details how to properly create a Choice object using `rm.Choice()`.

## Properties

| Property    | Type     | Optional | Description                                                                      |
|-------------|----------|----------|----------------------------------------------------------------------------------|
| name        | string   |          | The name of the choice. Will be displayed in the page.                           |
| destination | [[Page]]     | ✔         | The page to which the menu will go if this choice is selected. Either this or `onChoose` must be supplied, but not both.|

## Methods

### value(self, menu, lang)

| Parameter | Type |
|-|-|
| self | [[Choice]] |
| menu | [[Menu]] |
| lang | lang table |

A function to get the value of the choice. If this function is supplied, the returned string will be put in brackets after the name.

**Returns:** string

### onChoose(self, menu, lang)

| Parameter | Type |
|-|-|
| self | [[Choice]] |
| menu | [[Menu]] |
| lang | lang table |

A function to be executed if this choice is selected. Either this or `destination` must be supplied, but not both. Returns the next page to go to, or `true` to go back to the previous page.

**Returns:** [[Page]]