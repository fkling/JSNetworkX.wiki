This document contains guidelines and technical information for contributors.

- [Style Guidelines](#style-guidelines)
- [Code Organization](#code-organization)
- [How to test](#how-to-test)
- [How to build](#how-to-build)
- [Technical details](#technical-details)
 - [ES6](#es6)
 - [Async functions](#async)
 - [Maps and Sets](#maps-and-sets)

## Style Guidelines

**Indentation:** 2 spaces per level

**Line Width:** 80 characters  
Here are some examples of how to break long lines:

```js
// Keep everything in one line if it fits
var foo = bar(a, b, c);

// Break on the assignment operator if it makes the value fit in one line
var foo =
  imagineThisIsAReallLongName(a, b, c);

// If it doesn't, break on arguments, one per line
var foo = imagineThisIsAReallyLongName(
  a,
  b,
  c
);
```

**Control Structures:**
- Always use a block
- Space between keyword and parenthesis
- Alternate block goes on new line

Examples:

```
while (foo) {
 // ...
}

if (foo) {
  // ...
}
else {
  // ...
}
```

**Naming Conventions:** Variable and function names should be `camelCased`.

## Code Organization

### Repository Structure

The structure of the repository currently looks like

```test
mocha/
node/ (build folder, not tracked)
jsnx/
  _internals/
  algorithms/
  classes/
  contrib/
  ...
...
```

**`mocha/`**: contains unit tests helpers.

**`node-src/`**: Since the source code contains ES6 features, it can't directly run in Node.js (yet). As a pre-publishing step, the source is transformed to ES5 code and stored here.

**`jsnx/`**: is the root folder of JSNetworkX's source.

**`jsnx/_internals/`**: contains helper modules for JSNetworkX. They don't correspond to any modules of NetworkX. If any, the implement equivalent functionality that the Python standard library provides. Most of them are not exposed to client code.

**`jsnx/contrib/`**: Sometimes we have to or want to provide additional functionality to the client, that NetworkX doesn't provide. These modules go into this folder.

**`jsnx/algorithms/`**, **`jsnx/classes/`**, etc: We try to keep the same structure as NetworkX. That makes it easier to keep track of what was ported.

All tests modules should go into their respective `__tests__` folder and are suffixed with `-test.js`.

### Using NPM modules

You should feel free to use any NPM module that you need. However, keep in mind that in the end, the whole library is packaged into a single JS file. Thus you should avoid using externals if you can. Modules that can be used throughout the code base are worthier to have as a dependency.

## How to test

When porting code from NetworkX, you have to port the tests as well. If you add new modules to `_internals/` or `contrib/`, please write unit tests for them as well.

We use [mocha](http://mochajs.org/) as testing framework, with [chai](http://chaijs.com/) as assertion library. Specifically, we are using the `exports` interface and `assert` assertions.

In most cases the unit tests are similarly structured as the Python unit tests, and you can simply export a single object where each function becomes a test:

```js
exports.TestName = {
  test_somethingA: function() { },
  test_somethingB: function() { },
};
```

Each test module has access to the global variables `assert` and `utils`. `utils` refers to `jsnx/_internals/index.js` and contains a couple of helper functions.

To run the tests, execute

    gulp test

If you only want to run a specific test, you can pattern match on the path using the `-p` option:
 
    // only runs jsnx/algorithms/__tests__/dag-test.js
    gulp test -p dag

## How to Build

TODO

## Technical Details

TODO