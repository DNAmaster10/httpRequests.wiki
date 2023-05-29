# PrintRequestsToConsole

Default : false

Setting this option to "true" enables logging of many parts of requests being sent and received. If something isn't working, try enabling this first and see what gets logged to the console.

# SendResponseCodeToPlayer

Default : true

Toggles whether the HTTP response code should be sent to the player via the in-game chat.

# SendResponseBodyToPlayer

Default : false

Toggles whether the HTTP response body should be sent to the player via the in-game chat.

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

# AllowCommandBlockMinecartSender

Default : true

Toggling this option allows / forbits requests from being sent from in game command block minecarts.

# AllowConsoleSender

Default : true

Toggling this option allows / forbids requests from being sent from the console.

# AllowOtherSender

Default : false

Toggling this option allows / forbids any other interfaces from sending http requests.

# UseWhitelist

Default : false

Enables / disables the use of the whitelist

## Whitelist

When UseWhitelist is set to true, requests will only be sent to addressed found within the whitelist.txt file

# UseBlacklist

Default : false

Enables / disables the use of the blacklist

## Blacklist

When UseBlacklist is set to true, requests will not be sent to any addresses found within the blacklist.txt file

# UseGlobalCooldown

Default : false

When set to true, the plugin will wait the specified amount of time in-between sending requests, regardless of the address. For example, by default, I cannot send a request to both http://google.com and http://youtube.com within 500 milliseconds of each request. This helps to prevent the server being used for executing a DOS attack. Setting this to true while UseUrlSpecificCooldown is also set to true may produce unexpected behaviour, so don't.

Note: With this enabled, a maximum of only 1 request can be sent per tick, regardless of cooldown time specified.

## GlobalCooldownMs

Default : 500

The amount of time in milliseconds that must pass between each request before a new request can be sent.

# UseUrlSepcificCooldown

Default : true

When set to true, the plugin will wait the specified amount of time in-between sending requests to the same address. For example, by default, I can send two requests to both http://google.com and http://youtube.com with as little delay in-between the requests as possible, however, trying to send two requests to http://google.com within a timeframe less than what's specified by UrlSpecificCooldown, the second request will be added to the queue until ready, or disregarded. This is the recommended method for preventing the server from being used to execute a DOS attack. Do not enable this at the same time as UseGlobalCooldown, as it could produce some unexpected behaviour.

Note: With this enabled, a maximum of 1 request can be sent per tick per address if the cooldown allows. Any more than this is not possible currently.

## UrlSpecificCooldown

Default : 500

Specifies the amount of time in milliseconds to be used with URL specific cooldown.

# MaxQueueSize

Default : -1

Determines the maximum size of the queue, with -1 being infinite. For URL specific cooldown, a separate queue of the specified size is used for each individual address. Requests are temporarily stored in a queue if the cooldown has not yet expired. While this cannot be disabled, it's possible to "stop" the queue by setting the size to 1, meaning only one request can be stored in the queue at a time.

# SpaceCharacter

Default : -#-

It's impossible to use spaces in the "values" part of the /httpsend command. This is because the plugin will view it as a separate argument in the command.

For example, if I wanted to send the text "Hello World!" in a POST request, I need to replace all space characters with the character specified by this config option. By default, this command would look like: /httpsend POST http://example.com text="Hello-#-World!"

Upon sending the request, the plugin will replace all instances of this character or sequence of letters with spaces.

# AllowReload

Default : true

Toggling this option allows / disallows the plugin's config to be reloaded without having to restart the server.

# AllowWhitelistReload

Default : true

Toggling this option allows / disallows the plugin's whitelist.txt file from being reloaded without having to restart the server.

# AllowBlacklistReload

Default : true

Toggling this option allows / disallows the plugin's blacklist.txt file from being reloaded without having to restart the server.

# AllowResponseProcessing

Default : false

Enables / disables processing of HTTP responses received by the server. This can be dangerous if you don't know what you are doing. Please refer to the section of this wiki on Request Processing to find out more.

# UseResponseWhitelist

Default : false

Enables / disables the use of processing whitelist. With this enabled, only if the response is received from an address in the responseWhitelist.txt file will the response processing script be run. Allows for administrators to only process responses from trusted addresses, such as their own websites.

# UseResponseBlacklist

Default : false

Enables / disables the use of processing blacklist. With this enabled, only if the response is received from an address not in the responseBlacklist.txt file will the response processing script be run. Allows for administrators to only process requests not from specific websites.