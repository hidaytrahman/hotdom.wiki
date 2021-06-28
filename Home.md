A lightweight library for DOM manipulation on the modern browser using plain javascript.

## Install

```
npm install hotdom --save
```

Yarn

```
yarn add hotdom
```

### Usage

```javascript
import dom from 'hotdom';

let el = dom.selectById(id);

dom.addClass(el, "first-class")
```


## Selector
Select dom with the help of methods
`select()`, `selectById()`, `selectByClass()`

[Read more [+]](https://github.com/hidaytrahman/hotdom/wiki/Selector)

## Getter
Get all attributes 

[Read more [+]](https://github.com/hidaytrahman/hotdom/wiki/Getter)


## classes
Add, remove and hasClass

[Read more [+]](https://github.com/hidaytrahman/hotdom/wiki/Manipulate-Classes)

## visibility
Hide and show selected elements.

[Read more [+]](https://github.com/hidaytrahman/hotdom/wiki/Visibility)


## Traversing
Select relational DOM `next()`, `prev()`, `parent()`, `firstChild()`

[Read more [+]](https://github.com/hidaytrahman/hotdom/wiki/Traversing)

## Utils
Load script file dynamically `loadScript()`, get query params value `getUrlParameter()` , convert array to object `convertArrToObj()`

[Read more [+]](https://github.com/hidaytrahman/hotdom/wiki/Utils)

## Browser Utils
[Read more [+]](https://github.com/hidaytrahman/hotdom/wiki/BrowserUtils)
