```lua
local reactionMenu = require("reactionMenu")

local value = "false"

local menu = {
	startPage = {
	    title = "Start Page!",
	    description = "This is the start page of this menu.",
		choices = {
		    {
		        name = "Set a setting",
		        value = function(self, lang)
		        	return value
		        end,
		        destination = {
		            title = "Set a setting",
		            description = "Reply to this message with the new setting",
		            isPrompt = true,
		            onPrompt = function(self, menu, lang, conn, message)
		            	value = message.content
		            	return true
		            end
		        }
		    },
		    {
		        name = "Do nothing, but with onChoose",
		        onChoose = function(self, menu, lang, conn)
		            return menu.startPage
		        end
		    },
		    {
		    	name = "Go to another page",
		    	destination = {
		    		title = "Empty page",
		    		description = "This page does nothing."
		    	}
		    }
		}
	}
}

client:on("messageCreate", function(message)
    reactionMenu.send(message.channel, message.author.id, menu, lang)
end)
```