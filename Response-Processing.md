Response processing can be a dangerous feature if used incorrectly. Because of this, it is advised that you only use this feature if you know what you are doing.

Response processing allows for administrators to run different commands on the server, depending on the information contained in the response body. It must be enabled in the config before it can be used.

Response processing code must be written in JavaScript. The file containing this JavaScript can be found at /plugins/HttpRequests/requestProcessing.js

Inside this file, you will find the following code:

function main (httpResponseCode, httpResponseBody, httpUrl, sender) {
    return 'nothing';
}
