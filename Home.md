## `How to use rqx?`
rqx is basically a library with one function. rqx name comes from `requirejs extended`. So in the most basic point, it is a function which extends and enhances the current `require` function which is implemented as a standard in NodeJS. So let's dig in the basic principles of rqx.

### `rqx does not use relative module paths`
Normally `require` function demands relative path for local modules. This attitude often causes problem while loading local modules. However in `rqx` this issue has been overcome. Thanks to the `dual module check`. So let me demonstrate this behaviour in an example:
```js
// Let's assume we have a local module called NativeObject next to our script
// with require
const NativeObject = require('./NativeObject')
// with rqx
const NativeObject = rqx('NativeObject')
```
### `rqx has an intellisense for default exports`
One the most common problems you will encounter during using a module is forgetting about the fact that it maybe exported as default. Today web apps are highly dependent on Babel especially in production phase. Forgetting the way Babel handles modules can cause severe errors during development. Luckily `rqx` has its way of tackling this crucial problem.
```js
// Calc.js is a module transpiled with babel for production
// with require
const Calculator = require('./Calc').default
// with rqx
const Calculator = rqx('Calc')
```
Look how concise and safe `rqx` is.
### `rqx always prioritises node modules over local modules`
As a rule of thumb, `rqx` always prefers node modules to local modules.
```js
// Let's assume you have a local script called 'path.js'
const path = rqx('path') // This will load default path module from NodeJS
```