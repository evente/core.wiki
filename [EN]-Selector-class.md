`Selector` class functionality in `bjs` is based on `querySelectorAll` function and `Array` class. If you are using `jQuery` note that some selectors are provided by `jQuery` extensions (see [[ Links | [EN] Selector class#Links ]] section below) but `bjs` not supported them.

# Methods

## constructor
### Input parameters
1. `CSS` selector or array of `HTMLElement` objects or single `HTMLElement` object
2. `Selector` object which is base for new object
### Returned value
`Selector` object

## addClass
### Input parameters
1. String of `CSS` classes separated by space symbol or array of strings of `CSS` classes
### Returned value
`this`

# Usage
```js
let inputs = new bjs.Selector('input');
```
or
```js
let inputs = bjs('input');
```
or if you do not use `jQuery`
```js
let inputs = $('input');
```
also creates instance of `Selector` class.

# Links
[jQuery Selector Extensions](http://api.jquery.com/category/selectors/jquery-selector-extensions/)