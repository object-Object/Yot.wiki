This page details the properties and functions of the reactionMenu (`rm`) library.

## Properties

|Property|Type|Description|
|-|-|-|
|reactions|table|Table of all the emoji used as reactions in menus, with words (eg. `"exit"`) as keys.|
|validReactions|table|Lookup table of all the emoji used as reactions in menus, with the emoji as keys and `true` as values.|

## Functions

### rm.Choice(choice)

|Parameter|Type|
|-|-|
|choice|[[Choice]]|

Validates a Choice object and sets the type.

**Returns:** [[Choice]]

***

### rm.Menu(menu)

|Parameter|Type|
|-|-|
|menu|[[Menu]]|

Validates a Menu object, sets the default timeout if necessary, creates `storage` if necessary, and sets the type.

**Returns:** [[Menu]]

***

### rm.Page(page)

|Parameter|Type|
|-|-|
|page|[[Page]]|

Validates a Page object and sets the type.

**Returns:** [[Page]]

***

### rm.send(channel, authorId, menu, lang)

|Parameter|Type|
|-|-|
|channel|Channel|
|authorId|user-id-resolvable|
|menu|[[Menu]]|
|lang|lang table|

Starts a reaction menu.

**Returns:** nil
