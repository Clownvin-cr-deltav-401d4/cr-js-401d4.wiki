//Modules

NodeJS treats every file as a separate module.
NodeJS wraps each module in a wrapper function, which provides some very useful objects (such as exports and module) and also prevents top-level (declared in the "global" scope) variables from being truly global (as the wrapper acts as a closure).

To allow other modules to access parts of your module, you add the parts you want to make visible to the exports object, or by re-assigning the value of "exports" by assigning a new value to module.exports.

When a file is executed, require.main is set to the module object of that module. module provides a filename property, so you can find the entry point into the program with require.main.filename

Modules are cached in require.cache. That way, multiple require('file') calls wont load new modules each time, as long as it's already been loaded.

If there is no module with the name specified, Node will try to load the filename with .js, .json or .node extensions.

You can treat a whole folder as a module by creating a package.json with this format: 
{ "name" : "some-library",
  "main" : "./lib/some-library.js" }

Then you can import the module using require('./some-library')

If you forget the package.json, node will attempt to load ./some-library/index.js or .node instead.


All modules are wrapped in a function that provides an exports, require, module, __filename and __dirname objects/functions

__dirname = module's current directory.
__filename = module's filename... duh.

module.children = module objects required for the first time by this one.

When reassigning module.exports, it's common to reassign both with module.exports = exports = ...


//Test Driven Development

Reasons for TDD:
1. Forces you to think
2. Makes debugging easier - Easier to track, patch it and write a test for bug, test to make sure didn't break nuthin.
3. Makes coding more fun? We shall see...

Basic steps of TDD:
1. Write test that fails
2. Write code to pass test
3. Optimize/simplify code, making sure to pass test still

Inadvertently, it usually leads to:
More tests, which no one can argue is a bad thing.
Smaller, easier to understand code (since you have to write a test for it, it can't be obnoxious)

I went ahead and wrote a simple test too:
The function: 
'use-strict';
const add = (...nums) => nums.reduce((total, num) => total + num);
module.exports = add;

The tester: 
'use-strict';
const expect = require('chai').expect;

describe('add', () => {
  it('should add any amount of numbers together', () => {
    const add = require('./add');
    let count = 10000;
    while (count--) {
      const nums = [];
      let numOfNums = Math.random() * 20;
      let sum = 0;
      while (numOfNums-- > 0) {
        const num = 50_000 - (Math.random() * 100_000);
        sum += num;
        nums.push(num);
      }
      expect(add(...nums)).to.deep.equal(sum);
    }
  });
});


//Travis CI

I read that stuff, I still have no idea what travis ACTUALLY does. It just manages your node dependencies?

