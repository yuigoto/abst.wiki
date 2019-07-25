### Class: `AbstractRequestHandler`

Provides a basic interface used to standardize how request objects are created and used, also how we parse data before and after a request is made, or when an error happens.

You can either use a `baseUrl` and attach endpoint when making a request, or just provide a fully valid URL when doing so.

It also declares some helper methods to manage data interceptors before or after a request is made, or to parse error messages.

##### `new AbstractRequestHandler(baseUrl)`

- `baseUrl` _`<String>`_ Base URL to be used as root for all requests, its use is optional, but declaring it is mandatory. Must include protocol (http/https).

#### Properties

- `baseUrl` _`<String>`_ Base URL used for requests.;
- `headers` _`<String>`_ Stores key/value pairs of parameters to be used as request headers.;
- `dataInterceptors` _`<Array<Function>>`_ Stores interceptor functions to parse data **before** a request is sent.;
- `errorInterceptors` _`<Array<Function>>`_ Stores interceptor functions to parse data **when an error happens** in a request.;
- `resultInterceptors` _`<Array<Function>>`_ Stores interceptor functions to parse data **after** a request is sent.;

> **NOTE:**
> 
> Interceptors execute on a chain reaction, with the result of the function being passed to the next one, and so on, until the last is executed and returned. Do mind this when declaring functions.

#### Declared Methods

##### `addDataInterceptor(callable)`

Appends a callable function to the `dataInterceptors` list.

Returns the index of the callable inside the array, so you can delete the interceptor, if necessary.

- `callable` _`<Function>`_ Callable to be used as data interceptor, receives data, returns modified data.
- **Returns**: _`<Number|Boolean>`_ Index of the callable function inside the interceptor array. Boolean `false` if provided interceptor is an invalid function.

##### `applyDataInterceptors(data)`

Applies interceptors to the data provided, returning it modified and/or parsed.

Executed before a request is made.

- `data` _`<*>`_ Data to be intercepted.
- **Returns**: _`<*>`_ Intercepted/modified data.

##### `removeDataInterceptor(index)`

Removes an interceptor function from the `dataInterceptors` array.

This method also changes the index values of the source array. Bear this in mind if you're storing a reference for each interceptor.

- `index` _`<Number>`_ Index of the callable function inside the array.
- **Returns**: _`<Boolean>`_ Status of the removal action.

##### `addErrorInterceptor(callable)`

Appends a callable function to the `errorInterceptors` list.

Returns the index of the callable inside the array, so you can delete the interceptor, if necessary.

- `callable` _`<Function>`_ Callable to be used as data interceptor, receives data, returns modified data.
- **Returns**: _`<Number|Boolean>`_ Index of the callable function inside the interceptor array. Boolean `false` if provided interceptor is an invalid function.

##### `applyErrorInterceptors(data)`

Applies interceptors to the data provided, returning it modified and/or parsed.

Executed when an error is thrown on the request cycle.

- `data` _`<*>`_ Data to be intercepted.
- **Returns**: _`<*>`_ Intercepted/modified data.

##### `removeErrorInterceptor(index)`

Removes an interceptor function from the `errorInterceptors` array.

This method also changes the index values of the source array. Bear this in mind if you're storing a reference for each interceptor.

- `index` _`<Number>`_ Index of the callable function inside the array.
- **Returns**: _`<Boolean>`_ Status of the removal action.

##### `addResultInterceptor(callable)`

Appends a callable function to the `resultInterceptors` list.

Returns the index of the callable inside the array, so you can delete the interceptor, if necessary.

- `callable` _`<Function>`_ Callable to be used as data interceptor, receives data, returns modified data.
- **Returns**: _`<Number|Boolean>`_ Index of the callable function inside the interceptor array. Boolean `false` if provided interceptor is an invalid function.

##### `applyResultInterceptors(data)`

Applies interceptors to the data provided, returning it modified and/or parsed.

Executed after a request is made.

- `data` _`<*>`_ Data to be intercepted.
- **Returns**: _`<*>`_ Intercepted/modified data.

##### `removeResultInterceptor(index)`

Removes an interceptor function from the `resultInterceptors` array.

This method also changes the index values of the source array. Bear this in mind if you're storing a reference for each interceptor.

- `index` _`<Number>`_ Index of the callable function inside the array.
- **Returns**: _`<Boolean>`_ Status of the removal action.

##### `addHeader(key, value)`

Adds a header to the request handler.

- `key` _`<String>`_ Parameter name.
- `value` _`<String|Number>`_ Parameter value.
- **Returns**: _`<AbstractRequestHandler>`_ Instance of self, so you can chain headers.

##### `clearHeaders()`

Clears all headers.

- **Returns**: _`<AbstractRequestHandler>`_ Instance of self, so you can chain headers.

##### `removeHeader()`

Removes a header from the request handler.

- `key` _`<String>`_ Parameter name.
- **Returns**: _`<AbstractRequestHandler>`_ Instance of self, so you can chain headers.

##### `setDefaultHeaders()`

Sets default headers, which forces sending as `form-urlencoded`.

- **Returns**: _`<AbstractRequestHandler>`_ Instance of self, so you can chain headers.

##### `isMethodValid(method)`

Checks if a HTTP method is valid or not.

- `method` _`<String>`_ Method name to test.
- **Returns**: _`<Boolean>`_

##### `isValidEndpoint(input)`

Checks if input is a valid endpoint/path-type string that can be attached to `baseUrl`.

- `input` _`<String>`_ String to validate.
- **Returns**: _`<Boolean>`_

##### `isValidUrl(url)`

Checks if input value is a valid URL with protocol.

- `url` _`<String>`_ URL to validate.
- **Returns**: _`<Boolean>`_

##### `trimSlashes()`

Trims slashes from the beginning and end of the string.

- `input` _`<String>`_ String to trim.
- **Returns**: _`<String>`_

#### Required Methods

##### `request(url, data, method)`

Executes a request either with the native `fetch` API or another library.

Returns a thenable object or the request data, if not using `async/await`, otherwise returns data.

If you've declared any data interceptor, it will be executed in this method, be it data, result or error interceptor.

- `url` _`<String>`_ If you set the `baseUrl`, you can use an endpoint and it'll be attached to the URL for making requests, you can also serve an empty value (so it'll use the base URL as the endpoint) or a full URL, with protocol, if using a custom request.

- `data` _`<*Type*>`_ A data object, might get parsed with interceptors.
- `method` _`<String>`_ The HTTP request method used.
- **Returns**: _`<Promise|*>`_
