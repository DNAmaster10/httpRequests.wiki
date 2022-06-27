Response processing can be a dangerous feature if used incorrectly. Because of this, it is advised that you only use this feature if you know what you are doing. It's recommended that you have a basic understanding of vanilla JavaScript before continuing.

Response processing allows for administrators to run different commands on the server, depending on the information contained in the response body. It must be enabled in the config before it can be used.

Response processing code must be written in JavaScript. The file containing this JavaScript can be found at /plugins/HttpRequests/requestProcessing.js

Inside this file, you will find the following code:

function main (httpResponseCode, httpResponseBody, httpUrl, sender) {
    return 'nothing';
}

The function "main" must always be present in order for response processing to work correctly, as this function is called by the plugin. Everything inside this function will be executed as if it were being executed in the browser.

When programming inside this function, you will have access to the following variables: httpResponseCode, httpResponseBody, httpUrl, sender.

httpResponseCode is the response code received by the server. You can use this to check if a request was successful or not.
httpResponseBody is the text received within the response.
httpUrl is the address the request was sent to.
sender is the name of the person who sent the request. If the request was not sent by a player, it will either have the value "console" or "command_block"

A value **MUST** be returned from this function, even if you don't want to do anything with the response. By default, the function returns "nothing". Returning this will do... well... nothing. The server will just move on. If the returned text does NOT equal "nothing", the server will execute it from the console as if it were a command.

For example, returning "say hello everyone!" will run say "hello everyone" as if it were being run from the console.
