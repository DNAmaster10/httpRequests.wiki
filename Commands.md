### httpsend

Usage : `/httpsend POST/GET http://example.com values optionalEncodingType`

Used to send http requests to a given address.

Either POST or GET must be specified at the first argument in the command. POST should always be used when sending more secure data. For more info on these two types of requests, refer here https://www.w3schools.com/tags/ref_httpmethods.asp

The address must be specified at the second argument in the command.

Values can be specified in the third argument of the command. This is optional, as it is possible to send an empty request. Two encoding types are currently supported; `application/x-www-form-urlencoded` and `application/json`. By default, values are sent as `application/x-www-form-urlencoded`. To send `application/x-www-form-urlencoded` values, you can do `/httpsend POST/GET http://example.com username="bob"&password="1234"`. Note that you do **NOT** need to specify the encoding type for this type of data. To send json encoded values, you can do `/httpsend POST/GET http://example.com {"username":"bob","password":"1234"} application/json`. Note that here, you **DO** need to include the encoding type at the end of the command.