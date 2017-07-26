Table of Contents
-----------------
- [Declarative Programming](https://github.com/omahajs/omahajs.github.io/wiki/Better-JavaScript#declarative-programming)
- [Point-free Programming](https://github.com/omahajs/omahajs.github.io/wiki/Better-JavaScript#point-free-programming)
- [Purity](https://github.com/omahajs/omahajs.github.io/wiki/Better-JavaScript#purity)
- [Fluency](https://github.com/omahajs/omahajs.github.io/wiki/Better-JavaScript#fluency)
- [Composition](https://github.com/omahajs/omahajs.github.io/wiki/Better-JavaScript#composition)

##Declarative Programming
> **Bottom Line**: *Avoid un-needed index variables and write cleaner code*

```javascript
// IMPERATIVE - tell software WHAT you want and HOW you want it
var arr = [1, 2, 3];
var doubledArray = [];
var i;
for (i = 0; i < arr.length; i++) {
    doubledArray[i] = arr[i] * 2;
}
// doubledArray => [2, 4, 6]
```

```javascript
// DECLARATIVE - tell software just WHAT you want
var doubledArray = [1, 2, 3].map(function(val) {return val * 2;});
// doubledArray => [2, 4, 6]
```

```javascript
// Declarative and point-free are friends
function double(val) {
    return val * 2;
}
var doubledArray = [1, 2, 3].map(double);
// doubledArray => [2, 4, 6]
```


##Point-Free Programming
> **Bottom Line**: *Write code that is more adaptable, readable, and succinct*

**Definition**: In *point-free programming*, functions are expressed as combinations of simpler functions without ever mentioning their arguments.


**Example**: Consider the function, `print(x)`:
```javascript
function print(x) {
    console.log(x);
}
```
Next, we use `print` to act on an array:
```javascript
// NOT point-free
[1, 2, 3].forEach(function printX(x) {
    print(x);
});

// point-free
[1, 2, 3].forEach(print);
```

##Purity
> **Bottom Line**: *Avoid unwanted [side effects](https://en.wikipedia.org/wiki/Side_effect_(computer_science)) and write code that performs more consistently*

```javascript
var obj = {
    foo: function() {console.log('bar');}
};

// NOT PURE
// This function depends-on/mutates external variables/state
function triggerFoo() {
    obj.foo();
}

// PURE
function triggerFoo(obj) {
    obj.foo();
}

// BONUS POINTS
function triggerFoo(obj) {
    if (typeof(obj.foo) === 'function') {
        obj.foo();
    }
}
```

- In practice, writing pure functions often results in writing functions with more parameters.  This "side effect" (pun *intended*) of writing more "mathematical" code, is mitigated by also utilizing concepts like [composability](#composition) to write smaller functions that serve as "building blocks" for larger and more complicated functions.
- A good article on functional purity was written by [André Staltz](http://staltz.com/is-your-javascript-function-actually-pure.html)

##Fluency
> **Bottom Line**: *Improve your code's readability with [function chaining](https://en.wikipedia.org/wiki/Fluent_interface)*

**Example**: Using [Underscore.js](http://underscorejs.org/):
```javascript
// WITHOUT chaining
var data = [];
data.push('Well begun is');
data.push('half done.');
data = data.join(' ');
return data; //'Well begun is half done.'
```
```javascript
// WITH chaining (and a little point-free goodness)
var _ = require('underscore'); //one could also use lodash
return _.chain([])
  .push('Well begun is')
  .push('half done.')
  .join(' ')
  .value(); //'Well begun is half done.'
```

**Example**: Using [jQuery](https://jquery.com/):
```javascript
// WITHOUT chaining
var $div = $('<div class="example" data-foo="bar">This is a sample div</div>');
```
```javascript
// WITH chaining
var $div = $('<div></div>')
  .addClass('example')
  .attr('data-foo', 'bar')
  .text('This is a sample div');
```

**Example**: Using [plain old ES5/6](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array):
```javascript
// Look Ma! No Underscore/lodash/rambda/whatever!
return []
  .concat(['Well begun is'])
  .concat(['half done.'])
  .join(' '); //'Well begun is half done.'
```

More examples of chaining in the wild:
- [Ramda](http://ramdajs.com/0.19.0/docs/#chain)
- [Lodash](https://lodash.com/docs#_)
- [D3.js](http://bl.ocks.org/mbostock/4062045)
- [Bluebird Promises Library](http://bluebirdjs.com/docs/api-reference.html)
- [JSVerbalExpressions](https://github.com/VerbalExpressions/JSVerbalExpressions)

## Composition
> **Bottom Line:** *Simplify your syntax and maximize modularity*

```javascript
// Building composite functions with functions
// Not a new concept
// Not unique to functional programming
let isNumberLike = val => !isNaN(Number(val));

console.log(isNumberLike(3));//true
console.log(isNumberLike('42'));//true
console.log(isNumberLike('foo'));//false

// Composing with an FP lib simplify your syntax
const {flow, negate} = require('lodash');
let isNumberLike = _.flow(Number, negate(isNaN));

console.log(isNumberLike(3));//true
console.log(isNumberLike('42'));//true
console.log(isNumberLike('foo'));//false
```