## Route Object ##

The route object is passed to the onValue function of each server path request.  For example, in the case of a GET request:

```js
server.GET(/*string:path*/).onValue(function (/*route:route*/) {});
```

### Route Methods ###

#### inject ####

```js
route.inject(/*object:injected*/);
```

The inject method allows for the addition of data into a route, either at definition time or at run time.  This can be used to add DB connections to your route, etc. or to bypass parts of the route by pre-evaluating data.  The top level keys in your object represent injectable keys while the values for those keys represent the injectable values.

```
aKey : { some : data }
anotherKey : 'string vaule'
aFunction : function () {}
```
In the example above, `aKey` and `anotherKey` would be available to the route, `{some : data}` would be injected if `aKey` were requested.

It's important to note that if you're using Bacon.js, you may not directly inject a stream.  As a work around you may inject a function which returns the stream for your use.

This method returns a reference to the route so you can chain it.

#### when ####

```js
when(/*string: name*/, /*array[string]: in*/, /*array[string]: out*/, /*function: fn*/, /*object: advOpts*/)
when(/*object: whenDefinition*/)
when([/*object:whenDefinition*/])
```

The when method is the workhorse of any route.  It defines what data is required for a specified function to run and some rules around how that function should be called.  There are 3 ways to call the function.

The most common method is the first in the code block above.  The parameters to this method are:

`name` The name of the function.  Used for debugging and error reporting purposes.  You may pass null though as a best practice you should specify a meaningful word or string.
`in` A list of the parameters (names, not types) you require for your function to run.  These are available to you as members of the second parameter passed to your function.
`out` A list of the parameters you're allowed to emit (see [emit](Emit))
`fn` A function to execute.  The signature of this function is `function(emit, input)`
`advOpts` A list of optional fields (listed below excluding name, params, produces and fn).

This method returns a reference to the route so you can chain it.

#### render ####

```js
render(/*array[string]: in*/, /*function: renderFn*/)
```

#### setCustomErrorHandler ####

```js
setCustomErrorHandler(/*function: errHandler*/)
```
This method sets a custom error handler,  The error handler function receives a [writer object](Writer), an HTTP error code, and a string description of the error.

This method returns a reference to the route so you can chain it.