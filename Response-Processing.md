Response processing can be a dangerous feature if used incorrectly. Because of this, it is advised that you only use this feature if you know what you are doing. It's recommended that you have a basic understanding of vanilla JavaScript before continuing.

Response processing allows for administrators to run different commands on the server, depending on the information contained in the response body. It must be enabled in the config before it can be used.

Response processing code must be written in JavaScript. The file containing this JavaScript can be found at /plugins/HttpRequests/requestProcessing.js

Inside this file, you will find the following code:

function main (httpResponseCode, httpResponseBody, httpUrl, senderType, senderName) {
    return 'nothing';
}

The function "main" must always be present in order for response processing to work correctly, as this function is called by the plugin. Everything inside this function will be executed as if it were being executed in the browser.

When programming inside this function, you will have access to the following variables: httpResponseCode, httpResponseBody, httpUrl, senderType, senderName.

httpResponseCode is the response code received by the server. You can use this to check if a request was successful or not.<br>
httpResponseBody is the text received within the response.<br>
httpUrl is the address the request was sent to.<br>
senderName is the name of the person who sent the request. If the request was not sent by a player, it will either have the value "console", "commandBlock", "commandMinecart", or "other".<br>
senderType is the type of sender that send the request. It will either have the value "player", "console", "commandBlock", "commandMinecart", or "other".<br>

A value **MUST** be returned from this function, even if you don't want to do anything with the response. By default, the function returns "nothing". Returning this will do... well... nothing. The server will just move on.

To return a command, the returned value must be prefixed with "command:". For example, `return ("command:say hello world");` <br>
This will cause the command "say hello world" to be executed from the console.
