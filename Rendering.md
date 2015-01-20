## Render function ##

The render function is a function on the route object.  This function can only be called once per route, subsequent calls are ignored.  The function takes one parameter, the render definition object, which specifies how to render the final output of the route.  One thing to note, although the render definition object looks similar to the when object, it's execution is different in that it's only called once when all when functions are finished.

## `render` definition object ##

The `render` definition object has 2 parameters.  These parameters are:

```js
{
     params: [],
     fn: function () {}
}
```

#### params ####
*required*

This specifies the parameters you require.  They will be passed to you as an object to the second parameter to your function.  Any value not produced during the process phase, or injected will be set to null in the second parameter to fn.

#### fn ####
*required*

The function to execute when all the parameters are ready.

`fn` signature:
```js
function fn(writer, input)
```

`writer` object:
```js
{
  writeBody: function(body),
  writePartial: function(chunk),
  setHeader: function(name, value),
  setCookie: function(name, value),
  setStatus: function(statusCode),
  done: function()
}
```