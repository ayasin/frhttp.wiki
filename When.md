## The when function ##

The route object has a `when` method which takes a single parameter (the `when` definition object).  The when method is chainable and returns a route object.

##`when` definition object ##

The `when` definition object is the meat of any route.  The following examples is an example of a `when` block.  Each field is described in detail below.

```js
{
    name : 'a name', /* not required */
    params : [], /* not required */
    produces : [], /* not required */
    takeMany: false /* not required */

    fn : function(produce, input) { produce.done()}, /* required */
    enter: function(input) { return input; }, /* not required */
    exit: function(output) { return output; }, /* not required */
}
```

#### name ####
*optional*

The name of the function, used for debugging and error reporting purposes. While this is optional it's highly recommended. 

#### params ####
*optional*

The parameters your function requires.  These will be passed to you as an object to the second parameter to your function.  If you don't require any parameters you can omit this field.

#### produces ####
*optional*

The parameters your function produces.

#### fn ####
*optional*

The function to execute when all the parameters are ready.

#### enter ####
*optional*

A function that will be called with the parameter object prior to calling fn.  The value returned from the enter function is passed to fn.  To prevent fn from being called return undefined from the enter function (allowing enter to be used as a filter function).

#### exit ####
*optional*

A function called after each value produced by fn.  The value returned by exit will be published instead of the value produced by fn.

#### takeMany ####
*optional*

If set to true, fn can be called each time params are available, otherwise fn will only be called the first time params are available.

## How when block execution works ##

A when block is executed when all the values it has declared in it's params array are available.  Initially the system looks for when blocks that can execute based on the URL variables, request headers, and/or any injected parameters.  It runs these blocks immediately (in no particular order).  Each time a block produces a value the system checks to see if any other when blocks are able to run, and if so begins executing them.  Once all the blocks finish, and no further blocks can be executed, the [render block](Rendering) is executed.  This means that not all blocks may execute.  If values required by a block are not ever available, it will not be executed.  This behavior simulates an `if` statement.