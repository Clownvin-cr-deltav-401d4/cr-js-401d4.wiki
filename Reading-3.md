# FS
It's literally just a module that allows you to access filesystem functionality, kind of like the java.io package (but with less stuff)

# Error-first callbacks
Basically, if you're writing something that takes a callback as a parameter, it's convention for the first parameter to be the error. Why the first? Because a callback could theoretically take any number of additional arguments, but if error is always first, then you always know how to pass an error to any callback instead of having to figure out where in the parameter list the error is supposed to go.

# Async Programming
Async programming in JS is like multi-threaded programming, but the threads are handled for you, basically. Multi-threaded programming really isn't that hard though...

I'm pretty sure you could still run "threads", by running async functions that do "work" until they're told not to. I'm not quite sure how the data would be passed between them, however. I'd have to try and write it to figure that one out.

Still, one of my favorite things to do in Java was work with threads, so I'm a bit sad that they don't exist in their raw form in JavaScript, at least by default afaik.

# YDKJS
The links were broken, but:
Promises = Java Futures
Callbacks are callbacks... you pass it to another function, and that function calls the callback when it's ready to.
async is a keyword that you put before "function" or the parameter list of an arrow function, and this makes it run asynchronously. This means that it "returns" a promise. 
Also, you can only await an async function inside an async function, which is a bit interesting. I guess it prevents programmers from accidentally stalling their applications by awaiting a function that'll never resolve?

# Jest Mocks
basically, jest provides:

jest.fn: Mock a function
jest.mock: Mock a module
jest.spyOn: Spy or mock a function

You can use these to mock dependencies that are outside of your control