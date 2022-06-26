# PrintRequestsToConsole

Default : false

Setting this option to "true" enables logging of many parts of requests being sent and received. If something isn't working, try enabling this first and see what gets logged to the console.

# AllowRequests

Default : true

Toggling this option completely enables / disables all requests from being sent.

# AllowPost

Default : true

Toggling this option enables / disables POST requests from being sent.

# AllowGet

Default : true

Toggling this option enables / disables GET requests from being sent.

# RequestTimeoutDuration

Default : 10000

The amount of time in milliseconds to wait before a response is received before timing out.

# AllowChatSender

Default : true

Toggling this option allows / forbids requests from being sent from the in game chat.

# AllowCommandBlockSender

Default : true

Toggling this option allows / forbids requests from being sent from in game command blocks.

# AllowConsoleSender

Default : true

Toggling this option allows / forbids requests from being sent from the console.

# UseWhitelist

Default : false

Enables / disables the use of the whitelist

## Whitelist

When UseWhitelist is set to true, the plugin will only send requests to addresses listed in the whitelist. Addresses can be separated by a ",". For example, www.example.com,http://google.com

# UseBlacklist

Default : false

Enables / disables the use of the blacklist

## Blacklist

WHen UseBlacklist is set to true, the plugin will only send requests to addresses not listed in the blacklist. Addresses can be separated by a ",". For example, www.example.com,http://google.com

# UseGlobalCooldown

Default : false

When set to true, the plugin will wait the specified amount of time in-between sending requests, regardless of the address. For example, by default, I cannot send a request to both google.com and youtube.com within 500 milliseconds of each request. This helps to prevent the server being used for executing a DOS attack. When set to true, URL specific cooldown no longer applies.

## GlobalCooldownMs

Default : 500

The amount of time in milliseconds that must pass between each request before a new request can be sent.

# UseUrlSepcificCooldown

Default : true

When set to true, the plugin will wait the specified amount of time in-between sending requests to the same address. For example, by default, I can send two requests to both google.com and youtube.com with as little delay in-between the requests as possible, however, trying to send two requests to google.com within a timeframe less than what's specified by UrlSpecificCooldown, the second request will not be sent. This is the recommended method for preventing the server from being used to execute a DOS attack.

## UrlSpecificCooldown

Default : 500

Specifies the amount of time in milliseconds to be used with URL specific cooldown.

# SpaceCharacter

Default : -#-

It's impossible to use spaces in the /httpsend command in the data part of the command. This is because the plugin will view it as a separate argument in the command.

For example, if i wanted to send the text "Hello World!" in a POST request, I need to replace all space characters with the character specified by this config option. By default, this command would look like: /httpsend POST http://example.com text=Hello-#-World!

Upon sending the request, the plugin will replace all instances of this character or sequence of letters with spaces.

# AllowReload

Default : true

Toggling this option allows / disallows the plugin's config to be reloaded without having to restart the server.