Middleware functions are basically functions that "do something" along a pipe.
They usually have access to the state of that pipe. In the case of Express, the state would be request, response, and the next middleware function.

This is useful for handling requests, since it allows you to "watch" all requests/responses that come through, and react accordingly (if even needed). And example of a middleware function would be a function that logs incomming request data.

in express, you would "bind" middleware by using something along the lines of:  
app.use('route', middlewareFunction)

The middleware functions get executed in the order in which they are binded.

app.use('route', preMethodMiddleware)
app.METHOD('route', methodMiddleware)
app.use('route', postMethodMiddleware)

There are also lots of freely available third party middlewares, that I'm sure we'll discuss at some point in class.