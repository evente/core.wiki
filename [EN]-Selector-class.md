`Selector` class functionality in `bjs` is based on `querySelectorAll` function and `Array` class. If you are using `jQuery` note that some selectors are provided by `jQuery` extensions (see [[ Links | [EN] Selector class#Links ]] section below).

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