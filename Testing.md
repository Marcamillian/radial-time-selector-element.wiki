I'm running tests using the npm module `tape`.

In order to import the element (that uses ES6 style import statements) - following [this](https://blog.webdevsimplified.com/2019-09/es6-modules-in-nodejs/) article
- installed the `esm` npm module
- run scripts that use it with `node -r esm ./tests/radialPositioning.js`



### Currently
Trying to test the custom element

In custom element the template is defined on `document.createElement`. The `document` object doesn't exist in node - so surrounded with a conditional to check if `document` is defined.

The class inherits from `HTMLElement` - which doesn't exist in the node environment.
I'm defining `HTMLElement` in the body (attempts to only define it if its not already defined have failed.

Got some tests working - running the tests with `node -r esm --inspect-brk ./tests/radialPositioning.js` in order to look at breakpoints.